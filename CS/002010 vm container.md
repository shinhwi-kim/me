
# VM (Virtual machine)

```
Hardware
   │
   ↓
Host OS
   │
   ↓
Hypervisor
   │
   ├── VM 1
   │    └── Guest OS
   │         └── Process
   │
   └── VM 2
        └── Guest OS
             └── Process
```
VM은 OS 자체를 하나 더 띄움

# Cotainer
> 별도의 OS를 가상화하는 기술이 아니라, Linux Kernel의 namespace와 cgroup 등의 기능으로 프로세스를 격리하고, filesystem을 통해 독립적인 user-space 환경을 제공하는 방식
```
Hardware
   ↓
Host Linux Kernel
   │
   ├── Process A
   ├── Container 1
   │    ├── Process
   │    └── Process
   │
   └── Container 2
        ├── Process
        └── Process
```
Container마다 별도의 Linux Kernel이 있는 게 아님
모두 **Host의 Linux Kernel을 공유**

#### HOW?

```
namespace:
  네트워크는 이것만 보여줘
  프로세스는 이것만 보여줘
  파일시스템은 이것만 보여줘

cgroup:
  CPU 최대 2 core
  Memory 최대 1GB
```

#### Namespace
> Namespace는 **Process가 보는 세상을 격리**

| Namespace | 격리하는 것                          |
| --------- | ------------------------------- |
| PID       | Process ID / Process visibility |
| Network   | 네트워크 인터페이스, routing, port       |
| Mount     | 파일시스템 mount                     |
| UTS       | hostname                        |
| IPC       | IPC resource                    |
| User      | UID/GID                         |
| Cgroup    | cgroup 관련 view                  |
(예시)
container A에서는 
```
Container PID 1 -> 
PID 2
```
만 보이지만 실제 HOST에서는
```
Host PID 10000 → Container PID 1
```

#### 독립적인 filesystem
container안에서 별도의 linux os가 있는 것처럼 **filesystem namespace + mount + root filesystem** 등을 이용해서 그렇게 보이게 만듬

#### cgroups
cpu/memory 사용량을 얼마나 사용할 수 있는지 지정

#### User Space in OS
```
Operating System
│
├── Kernel
│    ├── Process 관리
│    ├── Memory 관리
│    ├── Network
│    ├── File system
│    ├── Device
│    └── ...
│
└── User Space
     ├── bash
     ├── libc
     ├── apt
     ├── coreutils
     └── applications
```
OS를 kernel과 User space로 분리해서 보면 좋음
Container image에는 User space가 들어가서 해당 process가 그 환경에서 동작하는 것처럼 만들고, kernel은 host꺼를 공유

#### docker run 단순화
```
Docker
 │
 ├── Image filesystem 준비
 │
 ├── Namespace 생성
 │
 ├── cgroup 설정
 │
 ├── root filesystem 설정
 │
 └── Process 실행
          ↓
       /bin/...
```


#### dcoker에서 어떻게 user space를 host와 다른 걸 쓸 수 있나

mac에서 docker를 이용해 ubuntu container를 run하는 경우에
Ubuntu container는 Linux kernel을 필요로함
왜냐하면 Ubuntu의 User Space 프로그램들이 Linux System Call ABI를 기대하기 떄문에 (macOS = XNU kernel)

그래서 실제 구조는
```
Mac Hardware
      │
      ↓
macOS
      │
      ↓
Linux VM
      │
      │ Linux Kernel
      ↓
Docker Containers
      │
      ├── Ubuntu User Space
      ├── Alpine User Space
      └── Debian User Space
```
이런식이 됨

실제 실행을 보면
```
Mac 부팅
   ↓
Docker Desktop 실행
   ↓
Linux VM 실행
   ↓
Linux Kernel 실행
   ↓
Docker Engine 실행
   ↓
docker run
   ↓
Container 생성
```
