virtualenv는 이안 비킹 (Ian Bicking)이 시작한 오픈 소스 프로젝트로, 개발자가 프로젝트별로 작업 환경을 격리할 수 ​​있으므로 다른 패키지 버전을 쉽게 유지 관리 할 수 ​​있다.
예를 들어 Django 1.1과 Python 2.3을 기반으로하는 기존 Django 웹 사이트를 계승했지만 동시에 Python 2.6으로 작성해야하는 새 프로젝트를 작업할 수 있다. 이것은 필자가 작업하고 있는 프로젝트에 따라 필요한 Python 버전 (및 관련 패키지)이 둘 이상인 일반적인 경우이다.
virtualenv를 사용하면 다른 환경으로 쉽게 전환할 수 있으며 다른 시스템으로 전환하거나 프로덕션 서버 (또는 클라이언트의 워크 스테이션)에 소프트웨어를 배포해야하는 경우 동일한 패키지를 쉽게 재현할 수 있다.

virtualenv는 그 자체로도 정말 유용하지만 virtualenvwrapper의 도움을 받으면 모든 것을 좀 더 쉽게 할 수 있고 많은 가상 환경을 쉽게 구성 할 수 있다. http://virtualenvwrapper.readthedocs.org/en/latest/#features에서 모든 기능을 참조할 수 있다.

1. virtualenv와 virtualenvwrapper 설치
$ sudo pip install virtualenv 
$ sudo pip install virtualenvwrapper 

#모든 가상 환경을 포함한 폴더를 만들고 path를 export한다.
$ export VIRTENV=~/.virtualenvs 
$ mkdir -p $VIRTENV 

#래퍼를 활성화하기 위해 쉘 스크립트를 source(즉, 실행)한다.
$ source /usr/local/bin/virtualenvwrapper.sh 
 
#그리고 첫 번째 가상 환경을 만든다.
$ mkvirtualenv virt1 

2. virt1안에 좋아하는 패키지를 설치할 수 있다.
(virt1)user1:~$ pip install matplotlib 

3. ~/.bashrc 파일에 다음 행을 추가하는 것이 좋다.
source /usr/loca/bin/virtualenvwrapper.sh 

유용하고 자주 사용되는 명령은 다음과 같다.

mkvirtualenv ENV : ENV라는 이름의 가상 환경을 생성하고 활성화한다.
workon ENV : 이전에 생성된 ENV를 활성화한다
deactivate : 현재의 가상 환경에서 나간다.

pip는 패키지를 설치하는 실제적인 방법을 제공할 뿐만 아니라 시스템에 설치된 python 패키지와 해당 버전을 추적하기 위한 좋은 솔루션이다. pip freeze 명령어는 현재 환경에 설치된 모든 패키지를 프린트하고 버전 번호를 표시한다.
$ pip freeze matplotlib==1.4.3 mock==1.0.1 nose==1.3.6 numpy==1.9.2 pyparsing==2.0.3 python-dateutil==2.4.2 pytz==2015.2 six==1.9.0 wsgiref==0.1.2 


환경 (가상 환경 일 수도 있음)에서 다른 환경으로 프로젝트를 전송할 때 수신 환경은 코드가 제대로 실행될 수 있는지 확인하기 위해 필요한 모든 패키지가 원래 환경과 동일한 버전으로 설치되어 있어야한다 . 두 개의 서로 다른 환경이 동일한 패키지를 포함하지 않을 수도 있고, 더 나쁜 경우 동일한 패키지의 다른 버전을 포함할 수도 있기 때문에 문제가 될 수 있다. 이로 인해 프로그램 실행시 충돌이나 예기치 않은 동작이 발생할 수 있다

이 문제를 피하기 위해 현재 환경 설정의 복사본을 저장하는 pip freeze를 사용할 수 있다. 명령은 명령의 출력을 파일 requirements.txt에 저장한다.
$ pip freeze > requirements.txt 

새로운 환경에서는 이 파일을 사용하여 필요한 모든 라이브러리를 설치할 수 있다. 단순히 실행하면 된다:
$ pip install -r requirements.txt 

필요한 패키지는 모두 자동으로 지정된 버전으로 설치된다. 그렇게하면 코드가 사용되는 환경이 항상 동일하게 유지된다. 개발중인 모든 프로젝트에 대해 가상 환경과 requirements.txt 파일을 만드는 것이 좋다. 따라서 필요한 패키지를 설치하기 전에 다른 프로젝트와의 충돌을 피하기 위해 새로운 가상 환경을 만드는 것이 좋다.


한 기계에서 다른 기계로의 전반적인 작업 흐름은 다음과 같다.
• On machine 1: 기계1:

$ mkvirtualenv env1 
(env1)$ pip install matplotlib 
(env1)$ pip freeze > requirements.txt 
• On machine 2: 기계2
$ mkvirtualenv env2 
(env2)$ pip install -r requirements.txt 

