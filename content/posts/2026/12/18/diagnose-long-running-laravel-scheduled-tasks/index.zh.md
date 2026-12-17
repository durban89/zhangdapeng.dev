+++
title = "使用 ps 和 strace 排查 Laravel 长时间运行的定时任务"
slug = "diagnose-long-running-laravel-scheduled-tasks"
date = 2026-12-17
lastmod = 2026-12-17
description = "通过 Linux ps、进程父子关系和 strace 系统调用分析，排查 Laravel 长时间运行的定时任务，判断进程究竟是卡死还是正常运行的后台 Worker。"
tags = ["Laravel", "Linux", "PHP", "进程管理", "故障排查"]
categories = ["Development", "Linux"]

toc = true

image = "cover.png"
image_alt = "Diagnosing long-running Laravel scheduled tasks on Linux using ps and strace, with terminal process information, MySQL communication, and background worker monitoring."

+++

# 使用 ps 和 strace 排查 Laravel 长时间运行的定时任务

在排查 Laravel 定时任务时，如果发现某个 PHP 进程已经运行了几个小时甚至十几个小时，很容易认为这个进程已经卡死。

但实际上，进程运行时间长并不一定意味着出现了故障。

有些 Artisan 命令本身就是按照常驻后台 Worker 的方式设计的。它们会定期查询数据库，在有新任务时执行处理，没有任务时则进入休眠状态，等待下一轮查询。

本文通过一个实际的 Laravel 定时任务排查案例，介绍如何使用 Linux 的 `ps`、`strace` 等工具分析进程，判断一个长时间运行的 PHP 任务究竟是卡死了，还是正常工作的后台进程。

## 1. 查看进程信息

首先，通过以下命令查找 Laravel 定时任务：

```bash
ps -ef | grep qeeniao:push-message
```

得到类似下面的输出：

```text
nobody 943268 897747 0 Dec15 ? 00:00:00 sh -c (touch /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840; '/usr/local/bin/php' 'artisan' 'qeeniao:push-message' 0; rm /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840) > '/dev/null' 2>&1 &

nobody 943270 943268 0 Dec15 ? 00:00:02 /usr/local/bin/php artisan qeeniao:push-message 0
```

这里实际上存在两个进程：

| PID | 进程 | 说明 |
|---|---|---|
| 943268 | `sh -c` | 父级 Shell 进程 |
| 943270 | `php artisan` | 真正执行 Laravel 命令的 PHP 进程 |

它们之间的关系如下：

```text
943268 (sh)
    |
    └── 943270 (PHP)
            |
            └── qeeniao:push-message 0
```

其中，PHP 进程才是真正执行业务逻辑的进程。

### 理解 ps 输出中的时间字段

`ps -ef` 输出包含多个字段，其中比较容易混淆的是 `STIME` 和 `TIME`。

| 字段 | 含义 |
|---|---|
| UID | 运行进程的用户 |
| PID | 当前进程 ID |
| PPID | 父进程 ID |
| C | CPU 使用率相关指标 |
| STIME | 进程启动时间 |
| TTY | 关联的终端 |
| TIME | 累计 CPU 使用时间 |
| CMD | 执行的命令 |

例如：

```text
Dec15 ? 00:00:02
```

其中：

- `Dec15`：进程启动于 12 月 15 日。
- `00:00:02`：进程累计消耗的 CPU 时间只有 2 秒。

**TIME 并不是进程从启动到现在经过的总时间。**

例如，一个进程已经运行了 16 个小时，但大部分时间都在等待数据库响应或者执行 `sleep()`，那么它的 CPU 累计使用时间仍然可能只有几秒钟。

## 2. 查看进程的精确启动时间

如果需要知道进程具体是在什么时间启动的，以及已经运行了多久，可以使用：

```bash
ps -eo pid,lstart,etime,cmd | grep 943270
```

示例输出：

```text
943270 Tue Dec 15 18:32:01 2026 16:03:52 /usr/local/bin/php artisan qeeniao:push-message 0
```

这里有两个重要字段：

- `lstart`：进程的完整启动时间。
- `etime`：进程从启动到现在经过的总时间。

从结果可以看出，这个 PHP 进程已经连续运行了 16 个多小时。

但是，仅凭运行时间还不能判断进程是否卡死。

我们还需要进一步检查它正在执行什么操作。

## 3. 使用 strace 分析进程行为

Linux 提供了一个非常实用的工具：`strace`。

它可以跟踪进程执行的系统调用，帮助我们了解进程当前正在进行什么操作。

使用以下命令附加到 PHP 进程：

```bash
strace -p 943270
```

可能会看到类似下面的输出：

```text
sendto(7, "...select * from `push_message`...", 146, MSG_DONTWAIT, NULL, 0) = 146

poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1

recvfrom(7, "...", 120, MSG_DONTWAIT, NULL, NULL) = 120

poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1

recvfrom(7, "...", 165, MSG_DONTWAIT, NULL, NULL) = 165

...

nanosleep({tv_sec=10, tv_nsec=0}
```

虽然输出看起来比较复杂，但其中几个系统调用非常关键。

### 3.1 sendto：发送数据库查询

```text
sendto(7, "...select * from `push_message`...", ...)
```

这表示进程正在通过文件描述符 7 发送数据。

从其中可以看到 SQL 语句片段：

```sql
select * from `push_message`
```

说明 PHP 正在与 MySQL 通信，并执行涉及 `push_message` 表的查询。

### 3.2 poll：等待数据到达

```text
poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1
```

`poll()` 用于监控文件描述符的状态。

这里涉及几个重要标志：

- `POLLIN`：文件描述符已经有数据可读。
- `POLLERR`：发生错误。
- `POLLHUP`：连接挂断。
- `86400000`：等待超时时间，单位为毫秒，相当于 24 小时。

这里需要注意，24 小时只是本次等待的最大超时时间，并不代表进程一定会等待 24 小时。

只要文件描述符出现可读事件，`poll()` 就可能提前返回。

### 3.3 recvfrom：接收数据库响应

```text
recvfrom(7, "...", 165, MSG_DONTWAIT, NULL, NULL) = 165
```

这表示进程正在从 Socket 接收数据。

返回的数据包含 MySQL 协议相关信息，可能包括查询结果、字段定义等内容。

因此，结合前面的 `sendto()` 和 `poll()`，可以确认进程正在与数据库进行通信，而不是完全没有活动。

### 3.4 nanosleep：休眠 10 秒

最值得关注的是这一行：

```text
nanosleep({tv_sec=10, tv_nsec=0}
```

它表示进程正在请求休眠 10 秒。

结合前面观察到的数据库查询，可以推测这个命令采用了周期性轮询的执行方式：

1. 查询数据库中是否存在待处理的消息。
2. 如果有消息，则执行推送处理。
3. 如果暂时没有任务，则休眠 10 秒。
4. 休眠结束后，再次查询数据库。
5. 不断重复上述过程。

这种方式是比较常见的轻量级后台 Worker 实现方案。

需要注意，单独看到一次 `nanosleep()` 并不能证明程序一定存在无限循环。还需要结合多轮系统调用观察结果，或者检查 Artisan 命令的实际代码。

## 4. 为什么进程会运行这么长时间？

当前执行的命令是：

```bash
php artisan qeeniao:push-message 0
```

从系统调用来看，它更像是一个常驻后台 Worker，而不是执行一次就退出的普通 Artisan 命令。

它可能采用类似下面的代码结构：

```php
while (true) {
    $messages = DB::table('push_message')
        ->where('status', 0)
        ->get();

    if ($messages->isNotEmpty()) {
        foreach ($messages as $message) {
            // 处理待推送消息
        }
    }

    sleep(10);
}
```

以上仅用于说明轮询 Worker 的实现思路，并不是实际项目中的源代码。

这种 Worker 的工作方式是：

- 不断查询数据库。
- 有任务时执行处理。
- 没有任务时进入休眠。
- 休眠结束后继续查询。

只要没有主动停止进程，或者程序没有发生异常，它就会一直运行。

这也解释了为什么：

- 进程可以运行十几个小时。
- CPU 使用率非常低。
- 数据库查询会周期性出现。
- 大部分时间进程都处于休眠状态。

因此，进程运行时间长，并不意味着它一定出现了死锁或者卡死。

## 5. 理解 Laravel 定时任务生成的 Shell 命令

在父进程中，我们看到了一段类似这样的命令：

```bash
sh -c (
    touch /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840;

    '/usr/local/bin/php' 'artisan' 'qeeniao:push-message' 0;

    rm /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840
) > '/dev/null' 2>&1 &
```

这段命令主要执行三个操作：

1. 创建一个与 Laravel 调度后台执行相关的临时文件。
2. 执行 Laravel Artisan 命令。
3. Artisan 命令退出后，删除对应文件。

最后的 `&` 表示将整个命令放到后台执行。

这里有一个容易忽略的细节：

Shell 中的三个命令使用分号连接，按照顺序执行。

因此，只有当 PHP 命令执行结束后，后面的 `rm` 才会执行。

如果 PHP 命令本身是一个常驻 Worker，那么：

- PHP 进程会持续运行。
- 外层 Shell 进程也会一直等待。
- 后续的文件删除操作不会执行。

### 需要注意 Laravel 的锁机制

这个 `schedule-<hash>` 文件与 Laravel 调度器的后台执行机制有关，不能直接将它等同于 `withoutOverlapping()` 创建的缓存互斥锁。

Laravel 的后台任务执行机制与 `withoutOverlapping()` 是不同的概念。

如果将一个永不主动退出的 Worker 通过调度器的后台执行方式启动，可能导致后台执行互斥锁长期占用，并影响后续调度。

因此，常驻 Worker 和周期性执行的定时任务最好采用不同的管理方式。

## 6. 如何判断进程是真的卡死还是正常运行？

排查长时间运行的 PHP 进程时，不要只看进程运行时间。

应该结合多个指标进行判断。

| 观察指标 | 可能的情况 |
|---|---|
| CPU 使用率持续较高 | 可能在执行大量计算，或者存在忙循环 |
| CPU 使用率非常低 | 可能正在休眠、等待或者轮询 |
| 周期性执行数据库查询 | 可能正在进行数据库轮询 |
| 反复出现 `nanosleep()` | 可能在按照固定间隔休眠 |
| 长时间出现 `poll()` | 可能正在等待 Socket 数据 |
| 持续出现网络错误 | 可能存在外部服务连接问题 |
| 业务数据长期没有变化 | 可能存在应用层处理异常 |

还可以使用以下命令查看进程状态：

```bash
ps -o pid,ppid,stat,%cpu,%mem,etime,time,cmd -p 943270
```

其中比较重要的字段：

- `STAT`：进程当前状态。
- `%CPU`：CPU 使用率。
- `%MEM`：内存使用率。
- `ETIME`：进程累计运行时间。
- `TIME`：累计 CPU 使用时间。

如果需要进一步检查进程打开的文件描述符，可以执行：

```bash
ls -l /proc/943270/fd/
```

也可以查看进程当前的系统调用：

```bash
cat /proc/943270/syscall
```

这些信息可以帮助我们判断进程是否正在与数据库通信、等待网络响应，或者处于休眠状态。

## 7. Laravel 常驻 Worker 的改进建议

如果某个 Artisan 命令本身就是一个需要长期运行的后台 Worker，更推荐将它作为独立服务管理，而不是当作普通的定时任务执行。

### 使用 Supervisor 管理进程

Supervisor 可以负责管理长期运行的 PHP 进程，并在进程意外退出时自动重新启动。

例如：

```ini
[program:qeeniao-push-message]
command=/usr/local/bin/php /var/www/qeeniao-crontab/artisan qeeniao:push-message 0
directory=/var/www/qeeniao-crontab
autostart=true
autorestart=true
user=nobody
redirect_stderr=true
stdout_logfile=/var/log/qeeniao-push-message.log
stopwaitsecs=60
```

需要确保配置的运行用户拥有访问 Laravel 项目、日志目录和 Storage 目录所需的权限。

### 增加日志记录

排查后台任务时，不建议直接将所有输出重定向到 `/dev/null`。

可以在关键位置记录日志：

```php
Log::info('Push message worker started');

Log::info('Checking pending messages');

Log::info('Push message worker sleeping');
```

这样可以更清楚地了解：

- Worker 是否正常启动。
- 是否查询到了待处理任务。
- 是否成功处理消息。
- 是否进入休眠。
- 是否出现异常。

### 增加数据库和 HTTP 请求超时

如果 Worker 需要访问 MySQL 或第三方 HTTP 接口，应当为数据库连接和 HTTP 请求设置合理的超时时间。

否则，当外部服务不可用时，Worker 可能一直阻塞在等待响应的过程中。

### 实现优雅退出机制

常驻 Worker 应该支持优雅退出，而不是完全依赖 `kill -9` 强制结束。

例如，在接收到停止信号后：

1. 不再接收新的任务。
2. 等待当前任务处理完成。
3. 释放相关资源。
4. 正常退出进程。

对于消息推送、订单处理等业务，这一点尤其重要，可以避免任务在执行过程中被意外中断。

## 总结

Laravel 定时任务运行十几个小时，并不一定代表程序出现了故障。

通过这次实际排查，我们获得了几个重要信息：

1. 使用 `ps` 确认了父级 Shell 进程和真正执行 PHP 命令的子进程。
2. 使用 `lstart` 和 `etime` 获取了进程的准确启动时间和运行时长。
3. 通过 `sendto()` 和 `recvfrom()` 确认进程正在与 MySQL 通信。
4. 通过 `poll()` 观察到进程正在等待 Socket 数据。
5. 通过 `nanosleep()` 发现程序存在 10 秒的休眠间隔。

综合这些信息，可以判断 `qeeniao:push-message` 很可能采用了数据库轮询的常驻 Worker 模式，而不是执行一次就退出的普通命令。

**最重要的一点：进程运行时间长，并不代表进程已经卡死。在终止一个长期运行的进程之前，应该先检查它实际执行的系统调用和应用程序逻辑。**

通过 `ps` 和 `strace` 等 Linux 工具，我们可以更准确地判断后台 PHP 进程的运行状态，避免误杀正常工作的服务。