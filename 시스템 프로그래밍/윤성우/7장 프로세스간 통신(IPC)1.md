커널 오브젝트는 두가지 상태 Signaled, Non-Signaled 상태가 존재하며 이는 커널 오브젝트 내부 변수로 존재.
프로세스 커널 오브젝트의 경우에 종료되었으면 Signaled 아니면 Non-Signaled이다. 이를 통해 프로세스가 종료되었는지 판단 가능.
WaitForSingleObject()가 대표적으로 커널 오브젝트의 핸들을 받아서 Signaled상태가 될 때까지 특정 시간 동안 기다리는 함수.