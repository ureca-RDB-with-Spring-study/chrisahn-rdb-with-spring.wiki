비용이슈 때문에 로컬에서 Docker로 적합한 환경을 구축하고 사용할 예정

## Docker 설치

- Docker Desktop이라는 프로그램을 이용해 로컬 PC환경에서 Docker를 쉽게 사용 가능함
- Windows의 경우 WSL이라 툴을 먼저 설치해야함
    - WSL은 윈도우 환경에서 리눅스를 가상 머신없이 직접 실행할 수 있게 해주는 기술
    - WSL2는 MS가 직접 최적화한 실제 리눅스 커널을 윈도우 위에 올린 방식임

> https://www.docker.com/products/docker-desktop/
> 
- 위 사이트에서 Docker Desktop을 설치하면 됨

<aside>
💡

**버그**

installer를 설치 후 installer 파일을 클릭하면 

`For security reasons C:\ProgramData\DockerDesktop must be owned by an elevated account` 

이런식으로 버그가 뜨는데, 이를 해결하기 위해서는 해당 폴더를 지워주고, 관리자 권한으로 실행한 PowerShell에 접속해서 새로 저 폴더를 해당 위치에 만들어주면 된다

</aside>