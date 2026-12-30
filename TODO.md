# План реализации CIS Debian Linux 13 Benchmark v1.1.0

В локальной версии на основе `cis-hardening` (`1a6fcb6`) есть задачи для 127 из 350 правил. Осталось реализовать 223 правила.

В списках правил `[x]` означает наличие кода, соответствие CIS проверяется отдельно. Номера страниц относятся к бенчмарку. Manual требует ручной проверки.

## Задачи, добавленные в `f3f6388`

- [x] 5.1.3 Ensure access to SSH private host key files is configured (Automated, стр. 564)
- [x] 5.1.4 Ensure access to SSH public host key files is configured (Automated, стр. 567)
- [x] 5.1.6 Ensure sshd Banner is configured (Automated, стр. 573)
- [x] 5.2.2 Ensure sudo commands use pty (Automated, стр. 621)
- [x] 5.2.3 Ensure sudo log file exists (Automated, стр. 624)
- [x] 5.2.6 Ensure sudo timestamp_timeout is configured (Automated, стр. 631)

## Задачи, добавленные в `c38cd69`

- [x] 5.2.1 Ensure sudo is installed (Automated, стр. 618)
- [x] 6.2.1.1 Ensure auditd packages are installed (Automated, стр. 816)
- [x] 6.2.1.2 Ensure auditd service is enabled and active (Automated, стр. 818)
- [x] 6.2.1.3 Ensure auditing for processes that start prior to auditd is enabled (Automated, стр. 820)
- [x] 6.2.1.4 Ensure audit_backlog_limit is configured (Automated, стр. 822)

## Доработки существующих правил

В этом разделе отмечены только подтверждённые в коде доработки. Проверка на Debian 13 остаётся открытой.

### Выполнено

- [x] 5.1 и 6.2 — подключены через `tasks/main.yml`. В `defaults/main.yml` флаги отключены до явного выбора правил в инвентаре.
- [x] 5.1.6 — файл `/etc/issue.net` создаётся до настройки SSH. Добавлены проверка текста, проверка эффективного баннера через `sshd -T` и `-C` для заданных контекстов и перечитывание конфигурации (стр. 573–574).
- [x] 5.2.6 — добавление и замена `timestamp_timeout` используют проверку `visudo -cf %s`.
- [x] 6.2.1.3–6.2.1.4 — два независимых блока в `40-custom.cfg` исправляют конфликтующие параметры GRUB. Очередь от 8192, большее значение сохраняется (стр. 820–823).
- [x] 6.2.2.1–6.2.2.4 — добавлены проверки размера и действий при нехватке места, задано `keep_logs`. Конфигурацию перечитывает auditd через `auditctl --signal reload` (стр. 825–834).
- [x] 6.2.3 — исправлен обработчик загрузки, согласованы флаги задач и шаблонов. Порог `auid` определяется по `UID_MIN` из `/etc/login.defs`.
- [x] 6.2.3.3–6.2.3.4 — пути журналов извлекаются из sudoers через `cvtsudoers`. Добавлен аудит изменения времени и `/etc/localtime` (стр. 844–849).
- [x] 6.2.3.8–6.2.3.10 — проверяется наличие сетевых путей, добавлен поиск SUID/SGID-файлов с учётом `nosuid` и `noexec` (стр. 857–866).
- [x] 6.2.3.9, 6.2.3.14 и 6.2.3.17 — исправлены ключи `system-locale` и `identity`.
- [x] 6.2.3.31 — добавлена проверка ссылок на `kmod` (стр. 930–932).
- [x] 6.2.3.34–6.2.3.36 — директивы `-c` и `-e 2` управляются отдельно. После загрузки проверяется вывод `augenrules --check` и выводятся активные правила (стр. 939–944).

### Осталось исправить

- [ ] 1.1.1 — подключить `cis_1.1.yml` через `section_01/tasks/main.yml` и явно задать значения флагов правил.
- [ ] 1.3.1.2 — в цикле по строкам путей GRUB использовать `item` вместо `item.path`.
- [ ] 1.3.1.4 — исключать управляемый файл по `item.path` вместо сравнения числа совпадений с путём. Исправить ссылку на отсутствующую группу в регулярном выражении.
- [ ] 5.1.1 — учитывать дополнительные пути из директив `Include`.
- [ ] 5.1 — проверять эффективные настройки через `sshd -T` и `-C` для блоков `Match`, учитывать приоритет директив и откатывать правку при ошибке проверки.
- [ ] 5.2 — подключить `cis_5.2.yml` в `section_05/tasks/main.yml` и задать значения флагов.
- [ ] 5.2.2 — исправить путь на `/etc/sudoers`, вынести поиск из вложенного `find`, зарегистрировать результат на уровне задачи и передавать `item` в `replace`. Проверить случай без совпадений.
- [ ] 5.2.6 — заменить флаг `deb13cis_rule_5_2_6` на `deb13cis_5_2_6`. При замене значения сохранять префикс `Defaults` и остальные параметры строки.
### Требуют проверки на тестовом хосте

- [ ] 5.1.6 — согласовать текст `deb13cis_sshd_banner`, задать `deb13cis_sshd_match_contexts` для используемых блоков Match и проверить баннер при входе.
- [ ] 6.2.2 — задать размер и действия по политике организации. Убедиться, что auditd применил их после перечитывания конфигурации.
- [ ] 6.2.3.36 (Manual) — сравнить `/etc/audit/rules.d/*.rules`, `/etc/audit/audit.rules` и вывод `auditctl -l`. После перезагрузки повторить проверку (стр. 943–944).
- [ ] 6.2.1.3–6.2.1.4 — после `update-grub` проверить параметры всех записей Linux, после перезагрузки проверить `/proc/cmdline`.
- [ ] 6.2.3 — проверить загрузку через `augenrules --load`, повторный запуск и фактическую регистрацию событий. Проверить предупреждение о перезагрузке при изменении заблокированного набора правил.
- [ ] 1.3.1.2 и 1.4.1 — проверить генерацию и загрузку GRUB и активацию профилей AppArmor на Debian 13 после перезагрузки.
- [ ] 1.3.1.4 и 3.3 — проверить приоритет постоянных настроек с более поздними файлами systemd-sysctl и настройками UFW. Проверить профили инвентаря для маршрутизаторов и асимметричной маршрутизации.
- [ ] 3.2.1–3.2.6 — проверить выгрузку выбранных модулей на тестовом хосте Debian 13.

## 1 Initial Setup

### 1.1 Filesystem

- [ ] 1.1.2.1.1 Ensure /tmp is tmpfs or a separate partition (Automated, стр. 63)
- [ ] 1.1.2.1.2 Ensure nodev option set on /tmp partition (Automated, стр. 67)
- [ ] 1.1.2.1.3 Ensure nosuid option set on /tmp partition (Automated, стр. 69)
- [ ] 1.1.2.1.4 Ensure noexec option set on /tmp partition (Automated, стр. 71)
- [ ] 1.1.2.2.1 Ensure /dev/shm is tmpfs or a separate partition (Automated, стр. 74)
- [ ] 1.1.2.2.2 Ensure nodev option set on /dev/shm partition (Automated, стр. 76)
- [ ] 1.1.2.2.3 Ensure nosuid option set on /dev/shm partition (Automated, стр. 78)
- [ ] 1.1.2.2.4 Ensure noexec option set on /dev/shm partition (Automated, стр. 80)
- [ ] 1.1.2.3.1 Ensure separate partition exists for /home (Automated, стр. 83)
- [ ] 1.1.2.3.2 Ensure nodev option set on /home partition (Automated, стр. 85)
- [ ] 1.1.2.3.3 Ensure nosuid option set on /home partition (Automated, стр. 87)
- [ ] 1.1.2.4.1 Ensure separate partition exists for /var (Automated, стр. 90)
- [ ] 1.1.2.4.2 Ensure nodev option set on /var partition (Automated, стр. 92)
- [ ] 1.1.2.4.3 Ensure nosuid option set on /var partition (Automated, стр. 94)
- [ ] 1.1.2.5.1 Ensure separate partition exists for /var/tmp (Automated, стр. 97)
- [ ] 1.1.2.5.2 Ensure nodev option set on /var/tmp partition (Automated, стр. 99)
- [ ] 1.1.2.5.3 Ensure nosuid option set on /var/tmp partition (Automated, стр. 101)
- [ ] 1.1.2.5.4 Ensure noexec option set on /var/tmp partition (Automated, стр. 103)
- [ ] 1.1.2.6.1 Ensure separate partition exists for /var/log (Automated, стр. 106)
- [ ] 1.1.2.6.2 Ensure nodev option set on /var/log partition (Automated, стр. 108)
- [ ] 1.1.2.6.3 Ensure nosuid option set on /var/log partition (Automated, стр. 110)
- [ ] 1.1.2.6.4 Ensure noexec option set on /var/log partition (Automated, стр. 112)
- [ ] 1.1.2.7.1 Ensure separate partition exists for /var/log/audit (Automated, стр. 115)
- [ ] 1.1.2.7.2 Ensure nodev option set on /var/log/audit partition (Automated, стр. 117)
- [ ] 1.1.2.7.3 Ensure nosuid option set on /var/log/audit partition (Automated, стр. 119)
- [ ] 1.1.2.7.4 Ensure noexec option set on /var/log/audit partition (Automated, стр. 121)

### 1.2 Package Management

- [ ] 1.2.1.1 Ensure the source.list and .source files use the Signed-By option (Manual, стр. 124)
- [ ] 1.2.1.2 Ensure weak dependencies are configured (Automated, стр. 127)
- [ ] 1.2.1.3 Ensure access to gpg key files are configured (Automated, стр. 129)
- [ ] 1.2.1.4 Ensure access to /etc/apt/trusted.gpg.d directory is configured (Automated, стр. 132)
- [ ] 1.2.1.5 Ensure access to /etc/apt/auth.conf.d directory is configured (Automated, стр. 134)
- [ ] 1.2.1.6 Ensure access to files in the /etc/apt/auth.conf.d/ directory is configured (Automated, стр. 136)
- [ ] 1.2.1.7 Ensure access to /usr/share/keyrings directory is configured (Automated, стр. 138)
- [ ] 1.2.1.8 Ensure access to /etc/apt/sources.list.d directory is configured (Automated, стр. 140)
- [ ] 1.2.1.9 Ensure access to files in /etc/apt/sources.list.d are configured (Automated, стр. 142)
- [ ] 1.2.1.10 Ensure repositories are set to https in /etc/apt/sources.list (Automated, стр. 144)
- [ ] 1.2.1.11 Ensure repositories are set to https in /etc/apt/sources.list.d directory (Automated, стр. 146)
- [ ] 1.2.1.12 Ensure AllowInsecureRepositories is configured (Automated, стр. 148)
- [ ] 1.2.1.13 Ensure AllowWeakRepositories is configured (Automated, стр. 150)
- [ ] 1.2.1.14 Ensure AllowDowngradeToInsecureRepositories is configured (Automated, стр. 152)
- [ ] 1.2.1.15 Ensure Acquire::Check-Date is configured (Automated, стр. 154)
- [ ] 1.2.2.1 Ensure updates, patches, and additional security software are installed (Manual, стр. 157)

### 1.3 Mandatory Access Control

- [ ] 1.3.1.3 Ensure all AppArmor Profiles are enforcing (Automated, стр. 165)

### 1.5 Configure Additional Process Hardening

- [ ] 1.5.1 Ensure fs.protected_hardlinks is configured (Automated, стр. 180)
- [ ] 1.5.2 Ensure fs.protected_symlinks is configured (Automated, стр. 184)
- [ ] 1.5.3 Ensure kernel.yama.ptrace_scope is configured (Automated, стр. 188)
- [ ] 1.5.4 Ensure fs.suid_dumpable is configured (Automated, стр. 193)
- [ ] 1.5.5 Ensure kernel.dmesg_restrict is configured (Automated, стр. 197)
- [ ] 1.5.6 Ensure prelink is not installed (Automated, стр. 201)
- [ ] 1.5.7 Ensure Automatic Error Reporting is configured (Automated, стр. 203)
- [ ] 1.5.8 Ensure kernel.kptr_restrict is configured (Automated, стр. 205)
- [ ] 1.5.9 Ensure kernel.randomize_va_space is configured (Automated, стр. 209)
- [ ] 1.5.10 Ensure core file size is configured (Automated, стр. 213)
- [ ] 1.5.11 Ensure systemd-coredump ProcessSizeMax is configured (Automated, стр. 215)
- [ ] 1.5.12 Ensure systemd-coredump Storage is configured (Automated, стр. 219)

### 1.6 Configure Command Line Warning Banners

- [ ] 1.6.1 Ensure /etc/motd is configured (Automated, стр. 224)
- [ ] 1.6.2 Ensure /etc/issue is configured (Automated, стр. 226)
- [ ] 1.6.3 Ensure /etc/issue.net is configured (Automated, стр. 228)
- [ ] 1.6.4 Ensure pam_motd is configured (Automated, стр. 230)
- [ ] 1.6.5 Ensure sshd warning Banner is configured (Automated, стр. 233)
- [ ] 1.6.6 Ensure access to /etc/motd is configured (Automated, стр. 235)
- [ ] 1.6.7 Ensure access to /etc/issue is configured (Automated, стр. 237)
- [ ] 1.6.8 Ensure access to /etc/issue.net is configured (Automated, стр. 239)
- [ ] 1.6.9 Ensure access to pam_motd file is configured (Automated, стр. 241)
- [ ] 1.6.10 Ensure access to sshd warning banner is configured (Automated, стр. 243)
- [ ] 1.6.11 Ensure update-notifier-motd.service is not in use (Automated, стр. 245)
- [ ] 1.6.12 Ensure update-notifier-motd.timer is not in use (Automated, стр. 248)

### 1.7 Configure GNOME Display Manager

- [ ] 1.7.1 Ensure GDM login banner is configured (Automated, стр. 252)
- [ ] 1.7.2 Ensure GDM disable-user-list is configured (Automated, стр. 257)
- [ ] 1.7.3 Ensure GDM screen lock is configured (Automated, стр. 261)
- [ ] 1.7.4 Ensure GDM automount is configured (Automated, стр. 266)
- [ ] 1.7.5 Ensure GDM autorun-never is configured (Automated, стр. 270)
- [ ] 1.7.6 Ensure XDMCP is not enabled (Automated, стр. 273)
- [ ] 1.7.7 Ensure Xwayland is configured (Automated, стр. 276)

## 2 Services

### 2.1 Configure Server Services

- [ ] 2.1.1 Ensure autofs services are not in use (Automated, стр. 280)
- [ ] 2.1.2 Ensure avahi daemon services are not in use (Automated, стр. 283)
- [ ] 2.1.3 Ensure dhcp server services are not in use (Automated, стр. 286)
- [ ] 2.1.4 Ensure dns server services are not in use (Automated, стр. 288)
- [ ] 2.1.5 Ensure dnsmasq services are not in use (Automated, стр. 290)
- [ ] 2.1.6 Ensure ftp server services are not in use (Automated, стр. 292)
- [ ] 2.1.7 Ensure ldap server services are not in use (Automated, стр. 295)
- [ ] 2.1.8 Ensure message access server services are not in use (Automated, стр. 297)
- [ ] 2.1.9 Ensure network file system services are not in use (Automated, стр. 300)
- [ ] 2.1.10 Ensure nis server services are not in use (Automated, стр. 302)
- [ ] 2.1.11 Ensure print server services are not in use (Automated, стр. 304)
- [ ] 2.1.12 Ensure rpcbind services are not in use (Automated, стр. 307)
- [ ] 2.1.13 Ensure rsync services are not in use (Automated, стр. 310)
- [ ] 2.1.14 Ensure samba file server services are not in use (Automated, стр. 312)
- [ ] 2.1.15 Ensure snmp services are not in use (Automated, стр. 314)
- [ ] 2.1.16 Ensure telnet server services are not in use (Automated, стр. 317)
- [ ] 2.1.17 Ensure tftp server services are not in use (Automated, стр. 319)
- [ ] 2.1.18 Ensure web proxy server services are not in use (Automated, стр. 321)
- [ ] 2.1.19 Ensure web server services are not in use (Automated, стр. 323)
- [ ] 2.1.20 Ensure xinetd services are not in use (Automated, стр. 326)
- [ ] 2.1.21 Ensure X window server services are not in use (Automated, стр. 328)
- [ ] 2.1.22 Ensure mail transfer agents are configured for local-only mode (Automated, стр. 330)
- [ ] 2.1.23 Ensure only approved services are listening on a network interface (Manual, стр. 333)

### 2.2 Configure Client Services

- [ ] 2.2.1 Ensure nis client is not installed (Automated, стр. 336)
- [ ] 2.2.2 Ensure rsh client is not installed (Automated, стр. 338)
- [ ] 2.2.3 Ensure talk client is not installed (Automated, стр. 340)
- [ ] 2.2.4 Ensure telnet client is not installed (Automated, стр. 342)
- [ ] 2.2.5 Ensure ldap client is not installed (Automated, стр. 344)
- [ ] 2.2.6 Ensure ftp client is not installed (Automated, стр. 346)

### 2.3 Configure Time Synchronization

- [ ] 2.3.1.1 Ensure a single time synchronization daemon is in use (Automated, стр. 350)
- [ ] 2.3.2.1 Ensure systemd-timesyncd configured with authorized timeserver (Automated, стр. 356)
- [ ] 2.3.2.2 Ensure systemd-timesyncd is enabled and running (Automated, стр. 360)
- [ ] 2.3.3.1 Ensure chrony is configured (Automated, стр. 363)
- [ ] 2.3.3.2 Ensure chrony is running as user _chrony (Automated, стр. 367)
- [ ] 2.3.3.3 Ensure chrony is enabled and running (Automated, стр. 369)

### 2.4 Job Schedulers

- [ ] 2.4.1.1 Ensure cron daemon is enabled and active (Automated, стр. 372)
- [ ] 2.4.1.2 Ensure access to /etc/crontab is configured (Automated, стр. 374)
- [ ] 2.4.1.3 Ensure access to /etc/cron.hourly is configured (Automated, стр. 376)
- [ ] 2.4.1.4 Ensure access to /etc/cron.daily is configured (Automated, стр. 378)
- [ ] 2.4.1.5 Ensure access to /etc/cron.weekly is configured (Automated, стр. 380)
- [ ] 2.4.1.6 Ensure access to /etc/cron.monthly is configured (Automated, стр. 382)
- [ ] 2.4.1.7 Ensure access to /etc/cron.yearly is configured (Automated, стр. 384)
- [ ] 2.4.1.8 Ensure access to /etc/cron.d is configured (Automated, стр. 386)
- [ ] 2.4.1.9 Ensure access to crontab is configured (Automated, стр. 388)
- [ ] 2.4.2.1 Ensure access to at is configured (Automated, стр. 393)

## 3 Network

### 3.1 Configure Network Devices

- [ ] 3.1.1 Ensure IPv6 status is identified (Manual, стр. 397)
- [ ] 3.1.2 Ensure wireless interfaces are not available (Automated, стр. 400)
- [ ] 3.1.3 Ensure bluetooth services are not in use (Automated, стр. 403)

### 3.2 Configure Network Kernel Modules

- [ ] 3.2.7 Ensure unneeded network protocol kernel modules are not available (Manual, стр. 425)

## 4 Host Based Firewall

### 4.1 Configure Uncomplicated Firewall

- [ ] 4.1.1 Ensure ufw is installed (Automated, стр. 545)
- [ ] 4.1.2 Ensure ufw service is configured (Automated, стр. 547)
- [ ] 4.1.3 Ensure ufw incoming default is configured (Automated, стр. 550)
- [ ] 4.1.4 Ensure ufw outgoing default is configured (Automated, стр. 552)
- [ ] 4.1.5 Ensure ufw routed default is configured (Automated, стр. 554)

## 5 Access Control

### 5.1 Configure SSH Server

- [ ] 5.1.7 Ensure sshd Ciphers are configured (Automated, стр. 575)
- [ ] 5.1.13 Ensure sshd KexAlgorithms is configured (Automated, стр. 589)
- [ ] 5.1.14 Ensure sshd post-quantum cryptography key exchange algorithms are configured (Manual, стр. 592)
- [ ] 5.1.17 Ensure sshd MACs are configured (Automated, стр. 599)

### 5.2 Configure privilege escalation

- [ ] 5.2.4 Ensure users must provide password for escalation (Automated, стр. 627)
- [ ] 5.2.5 Ensure re-authentication for privilege escalation is not disabled globally (Automated, стр. 629)
- [ ] 5.2.7 Ensure access to the su command is restricted (Automated, стр. 633)

### 5.3 Pluggable Authentication Modules

- [ ] 5.3.1.1 Ensure latest version of pam is installed (Automated, стр. 636)
- [ ] 5.3.1.2 Ensure latest version of libpam-modules is installed (Automated, стр. 638)
- [ ] 5.3.1.3 Ensure latest version of libpam-pwquality is installed (Automated, стр. 640)
- [ ] 5.3.1.4 Ensure latest version of cracklib-runtime is installed (Automated, стр. 642)
- [ ] 5.3.2.1 Ensure pam_unix module is enabled (Automated, стр. 645)
- [ ] 5.3.2.2 Ensure pam_faillock module is enabled (Automated, стр. 647)
- [ ] 5.3.2.3 Ensure pam_pwquality module is enabled (Automated, стр. 650)
- [ ] 5.3.2.4 Ensure pam_pwhistory module is enabled (Automated, стр. 653)
- [ ] 5.3.3.1.1 Ensure password failed attempts lockout is configured (Automated, стр. 658)
- [ ] 5.3.3.1.2 Ensure password unlock time is configured (Automated, стр. 660)
- [ ] 5.3.3.1.3 Ensure password failed attempts lockout includes root account (Automated, стр. 663)
- [ ] 5.3.3.2.1 Ensure password number of changed characters is configured (Automated, стр. 668)
- [ ] 5.3.3.2.2 Ensure password length is configured (Automated, стр. 671)
- [ ] 5.3.3.2.3 Ensure password complexity is configured (Manual, стр. 674)
- [ ] 5.3.3.2.4 Ensure password same consecutive characters is configured (Automated, стр. 678)
- [ ] 5.3.3.2.5 Ensure password maximum sequential characters is configured (Automated, стр. 681)
- [ ] 5.3.3.2.6 Ensure password dictionary check is enabled (Automated, стр. 684)
- [ ] 5.3.3.2.7 Ensure password quality checking is enforced (Automated, стр. 686)
- [ ] 5.3.3.2.8 Ensure password quality is enforced for the root user (Automated, стр. 688)
- [ ] 5.3.3.3.1 Ensure password history remember is configured (Automated, стр. 692)
- [ ] 5.3.3.3.2 Ensure password history is enforced for the root user (Automated, стр. 695)
- [ ] 5.3.3.3.3 Ensure pam_pwhistory includes use_authtok (Automated, стр. 698)
- [ ] 5.3.3.4.1 Ensure pam_unix does not include nullok (Automated, стр. 702)
- [ ] 5.3.3.4.2 Ensure pam_unix does not include remember (Automated, стр. 705)
- [ ] 5.3.3.4.3 Ensure pam_unix includes a strong password hashing algorithm (Automated, стр. 707)
- [ ] 5.3.3.4.4 Ensure pam_unix includes use_authtok (Automated, стр. 710)

### 5.4 User Accounts and Environment

- [ ] 5.4.1.1 Ensure password expiration is configured (Automated, стр. 714)
- [ ] 5.4.1.2 Ensure minimum password days is configured (Manual, стр. 717)
- [ ] 5.4.1.3 Ensure password expiration warning days is configured (Automated, стр. 720)
- [ ] 5.4.1.4 Ensure strong password hashing algorithm is configured (Automated, стр. 722)
- [ ] 5.4.1.5 Ensure inactive password lock is configured (Automated, стр. 725)
- [ ] 5.4.1.6 Ensure all users last password change date is in the past (Automated, стр. 727)
- [ ] 5.4.2.1 Ensure root is the only UID 0 account (Automated, стр. 730)
- [ ] 5.4.2.2 Ensure root is the only GID 0 account (Automated, стр. 732)
- [ ] 5.4.2.3 Ensure group root is the only GID 0 group (Automated, стр. 734)
- [ ] 5.4.2.4 Ensure root account access is controlled (Automated, стр. 736)
- [ ] 5.4.2.5 Ensure root path integrity (Automated, стр. 738)
- [ ] 5.4.2.6 Ensure root user umask is configured (Automated, стр. 741)
- [ ] 5.4.2.7 Ensure system accounts do not have a valid login shell (Automated, стр. 744)
- [ ] 5.4.2.8 Ensure accounts without a valid login shell are locked (Automated, стр. 746)
- [ ] 5.4.3.1 Ensure nologin is not listed in /etc/shells (Automated, стр. 749)
- [ ] 5.4.3.2 Ensure default user shell timeout is configured (Automated, стр. 751)
- [ ] 5.4.3.3 Ensure default user umask is configured (Automated, стр. 756)

## 6 Logging and Auditing

### 6.1 System Logging

- [ ] 6.1.1.1.1 Ensure journald service is active (Automated, стр. 764)
- [ ] 6.1.1.1.2 Ensure systemd-journal-remote service is not in use (Automated, стр. 766)
- [ ] 6.1.1.1.3 Ensure journald is configured to send logs to rsyslog (Automated, стр. 768)
- [ ] 6.1.1.1.4 Ensure journald log file access is configured (Manual, стр. 771)
- [ ] 6.1.1.1.5 Ensure journald log file rotation is configured (Manual, стр. 774)
- [ ] 6.1.1.1.6 Ensure journald Storage is configured (Automated, стр. 776)
- [ ] 6.1.1.1.7 Ensure journald Compress is configured (Automated, стр. 779)
- [ ] 6.1.2.1 Ensure rsyslog is installed (Automated, стр. 784)
- [ ] 6.1.2.2 Ensure rsyslog service is enabled and active (Automated, стр. 786)
- [ ] 6.1.2.3 Ensure rsyslog log file creation mode is configured (Automated, стр. 788)
- [ ] 6.1.2.4 Ensure rsyslog logging is configured (Manual, стр. 790)
- [ ] 6.1.2.5 Ensure rsyslog is configured to send logs to a remote log host (Manual, стр. 792)
- [ ] 6.1.2.6 Ensure rsyslog is not configured to receive logs from a remote client (Automated, стр. 794)
- [ ] 6.1.2.7 Ensure logrotate is configured (Manual, стр. 797)
- [ ] 6.1.2.8 Ensure rsyslog-gnutls is installed (Automated, стр. 799)
- [ ] 6.1.2.9 Ensure rsyslog forwarding uses gtls (Automated, стр. 801)
- [ ] 6.1.2.10 Ensure rsyslog CA certificates are configured (Manual, стр. 803)
- [ ] 6.1.3.1 Ensure access to all logfiles has been configured (Automated, стр. 807)

### 6.2 System Auditing

Для правил 6.2.2 и 6.2.3 добавлены задачи. В инвентаре укажите полный набор нужных событий 6.2.3.1–6.2.3.33. При включении хотя бы одного из них роль заново формирует `90-auditd.rules` по всем выбранным флагам.

- [x] 6.2.2.1 Ensure audit log storage size is configured (Automated, стр. 825)
- [x] 6.2.2.2 Ensure audit logs are not automatically deleted (Automated, стр. 827)
- [x] 6.2.2.3 Ensure system is disabled when audit logs are full (Automated, стр. 829)
- [x] 6.2.2.4 Ensure system warns when audit logs are low on space (Automated, стр. 832)
- [x] 6.2.3.1 Ensure modification of the /etc/sudoers file is collected (Automated, стр. 838)
- [x] 6.2.3.2 Ensure actions as another user are always logged (Automated, стр. 841)
- [x] 6.2.3.3 Ensure events that modify the sudo log file are collected (Automated, стр. 844)
- [x] 6.2.3.4 Ensure events that modify date and time information are collected (Automated, стр. 847)
- [x] 6.2.3.5 Ensure events that modify sethostname and setdomainname are collected (Automated, стр. 850)
- [x] 6.2.3.6 Ensure events that modify /etc/issue and /etc/issue.net are collected (Automated, стр. 853)
- [x] 6.2.3.7 Ensure events that modify /etc/hosts and /etc/hostname are collected (Automated, стр. 855)
- [x] 6.2.3.8 Ensure events that modify the system's network environment are collected (Automated, стр. 857)
- [x] 6.2.3.9 Ensure events that modify /etc/NetworkManager directory are collected (Automated, стр. 860)
- [x] 6.2.3.10 Ensure use of privileged commands are collected (Automated, стр. 863)
- [x] 6.2.3.11 Ensure unsuccessful file access attempts are collected (Automated, стр. 867)
- [x] 6.2.3.12 Ensure events that modify /etc/group information are collected (Automated, стр. 871)
- [x] 6.2.3.13 Ensure events that modify /etc/passwd information are collected (Automated, стр. 874)
- [x] 6.2.3.14 Ensure events that modify /etc/shadow and /etc/gshadow are collected (Automated, стр. 877)
- [x] 6.2.3.15 Ensure events that modify /etc/security/opasswd are collected (Automated, стр. 880)
- [x] 6.2.3.16 Ensure events that modify /etc/nsswitch.conf file are collected (Automated, стр. 883)
- [x] 6.2.3.17 Ensure events that modify /etc/pam.conf and /etc/pam.d/ information are collected (Automated, стр. 886)
- [x] 6.2.3.18 Ensure discretionary access control permission modification events chmod,fchmod,fchmodat,fchmodat2 are collected (Automated, стр. 889)
- [x] 6.2.3.19 Ensure discretionary access control permission modification events chown,fchown,lchown,fchownat are collected (Automated, стр. 892)
- [x] 6.2.3.20 Ensure discretionary access control permission modification events setxattr,lsetxattr,fsetxattr,removexattr,lremovexattr,fremovexattr collected (Automated, стр. 896)
- [x] 6.2.3.21 Ensure successful file system mounts are collected (Automated, стр. 900)
- [x] 6.2.3.22 Ensure session initiation information is collected (Automated, стр. 903)
- [x] 6.2.3.23 Ensure login and logout events are collected (Automated, стр. 906)
- [x] 6.2.3.24 Ensure unlink file deletion events by users are collected (Automated, стр. 909)
- [x] 6.2.3.25 Ensure rename file deletion events by users are collected (Automated, стр. 912)
- [x] 6.2.3.26 Ensure events that modify the system's Mandatory Access Controls are collected (Automated, стр. 915)
- [x] 6.2.3.27 Ensure successful and unsuccessful attempts to use the chcon command are collected (Automated, стр. 918)
- [x] 6.2.3.28 Ensure successful and unsuccessful attempts to use the setfacl command are collected (Automated, стр. 921)
- [x] 6.2.3.29 Ensure successful and unsuccessful attempts to use the chacl command are collected (Automated, стр. 924)
- [x] 6.2.3.30 Ensure successful and unsuccessful attempts to use the usermod command are collected (Automated, стр. 927)
- [x] 6.2.3.31 Ensure kernel module loading unloading and modification is collected (Automated, стр. 930)
- [x] 6.2.3.32 Ensure kernel "init_module" and "finit_module" loading unloading and modification is collected (Automated, стр. 933)
- [x] 6.2.3.33 Ensure kernel "delete_module" loading unloading and modification is collected (Automated, стр. 936)
- [x] 6.2.3.34 Ensure the audit configuration is loaded regardless of errors (Automated, стр. 939)
- [x] 6.2.3.35 Ensure the audit configuration is immutable (Automated, стр. 941)
- [x] 6.2.3.36 Ensure the running and on disk configuration is the same (Manual, стр. 943)
- [ ] 6.2.4.1 Ensure audit log files mode is configured (Automated, стр. 946)
- [ ] 6.2.4.2 Ensure audit log files owner is configured (Automated, стр. 949)
- [ ] 6.2.4.3 Ensure audit log files group owner is configured (Automated, стр. 952)
- [ ] 6.2.4.4 Ensure the audit log file directory mode is configured (Automated, стр. 954)
- [ ] 6.2.4.5 Ensure audit configuration files mode is configured (Automated, стр. 957)
- [ ] 6.2.4.6 Ensure audit configuration files owner is configured (Automated, стр. 959)
- [ ] 6.2.4.7 Ensure audit configuration files group owner is configured (Automated, стр. 961)
- [ ] 6.2.4.8 Ensure audit tools mode is configured (Automated, стр. 963)
- [ ] 6.2.4.9 Ensure audit tools owner is configured (Automated, стр. 966)
- [ ] 6.2.4.10 Ensure audit tools group owner is configured (Automated, стр. 968)

### 6.3 Configure Integrity Checking

- [ ] 6.3.1 Ensure AIDE is installed (Automated, стр. 971)
- [ ] 6.3.2 Ensure filesystem integrity is regularly checked (Automated, стр. 973)
- [ ] 6.3.3 Ensure cryptographic mechanisms are used to protect the integrity of audit tools (Automated, стр. 975)

## 7 System Maintenance

### 7.1 Configure system file and directory access

- [ ] 7.1.11 Ensure world writable files and directories are secured (Automated, стр. 1001)
- [ ] 7.1.12 Ensure no files or directories without an owner and a group exist (Automated, стр. 1005)
- [ ] 7.1.13 Ensure SUID and SGID files are reviewed (Manual, стр. 1008)

### 7.2 Local User and Group Settings

- [ ] 7.2.1 Ensure accounts in /etc/passwd use shadowed passwords (Automated, стр. 1012)
- [ ] 7.2.2 Ensure /etc/shadow password fields are not empty (Automated, стр. 1015)
- [ ] 7.2.3 Ensure all groups in /etc/passwd exist in /etc/group (Automated, стр. 1017)
- [ ] 7.2.4 Ensure shadow group is empty (Automated, стр. 1019)
- [ ] 7.2.5 Ensure no duplicate UIDs exist (Automated, стр. 1021)
- [ ] 7.2.6 Ensure no duplicate GIDs exist (Automated, стр. 1023)
- [ ] 7.2.7 Ensure no duplicate user names exist (Automated, стр. 1025)
- [ ] 7.2.8 Ensure no duplicate group names exist (Automated, стр. 1027)
- [ ] 7.2.9 Ensure local interactive user home directories are configured (Automated, стр. 1029)
- [ ] 7.2.10 Ensure local interactive user dot files access is configured (Automated, стр. 1033)
- [ ] 7.2.11 Ensure local interactive user dot directories access is configured (Automated, стр. 1038)
