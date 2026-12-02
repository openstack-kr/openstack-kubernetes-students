0단계. 실습 환경 준비 및 도구 설치
============================================================

이 단계의 목표와 실행 위치
------------------------------------------------------------

이 단계에서는 Ubuntu 호스트가 VM을 실행할 수 있는지
확인하고 필요한 도구를 설치합니다.

서버에 SSH로 접속한 ``lab`` 계정에서 진행합니다.
아직 노드 VM에 접속하여 작업하는 단계가 아닙니다.
서버 이름과 계정을 확인하고 필요한 자료를 준비한 뒤
시작합니다.

먼저 호스트에서 VM을 실행할 수 있는지 확인합니다.
서버에 SSH로 접속한 뒤 아래 명령을 실행합니다.

이 문서의 셸 명령은 별도 표시가 없으면 Ubuntu 서버에서
실행합니다.

.. code-block:: bash

   systemd-detect-virt
   ls -l /dev/kvm
   lscpu
   free -h
   lsblk
   df -h /
   id

실습 서버에서 ``systemd-detect-virt`` 결과는 ``none`` 이었고,
CPU의 ``vmx`` 플래그와 ``/dev/kvm`` 을 확인했습니다.

루트 파일시스템에는 약 452 GB가 남아 있었습니다.
별도로 확인된 250 GB 장치 ``rbd0`` 는 용도를 확인하지
못해 사용하지 않았습니다.

처음 사용하는 명령 읽기
------------------------------------------------------------

``systemd-detect-virt`` 는 현재 운영체제가 가상 환경에서
실행되는지 확인합니다.

실습 기록의 ``none`` 은 감지된 가상화 환경이 없다는
뜻입니다. ``/dev/kvm`` 은 Linux가 하드웨어 가상화 기능을
사용할 때 접근하는 장치입니다.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - 명령어
     - 역할
   * - ``systemd-detect-virt``
     - 가상화 환경 여부 확인
   * - ``ls -l /dev/kvm``
     - KVM 장치 및 접근 권한 확인
   * - ``lscpu``
     - CPU 정보 확인
   * - ``free -h``
     - 메모리 사용량 및 여유 공간 확인
   * - ``lsblk``
     - 저장 장치 구성 확인
   * - ``df -h /``
     - 루트 파일시스템의 여유 공간 확인
   * - ``id``
     - 현재 사용자와 소속 그룹 확인

위 명령은 시스템 상태를 조회하기 위한 명령이며,
VM을 생성하거나 시스템 설정을 변경하지 않습니다.

계정과 접속 키 준비
------------------------------------------------------------

호스트에서 ``sudo -v`` 로 관리자 권한을 확인합니다.
``lab`` 은 실습용 호스트 계정입니다.

계정이 없다면 서버 관리자에게 SSH 공개키 등록과
sudo 권한을 요청합니다.

아래 키는 다음 단계에서 호스트가 네 VM에 접속할 때
사용합니다.

.. code-block:: bash

   mkdir -p ~/.ssh ~/logs
   chmod 700 ~/.ssh
   test -f ~/.ssh/id_vm_ed25519 || ssh-keygen -t ed25519 -f ~/.ssh/id_vm_ed25519
   ls ~/.ssh/id_vm_ed25519.pub

cloud-init에는 끝이 ``.pub`` 인 공개키만 등록합니다.

키에 암호를 설정했다면 Ansible 실행 전에
``ssh-agent`` 에 키를 등록합니다.

계정의 KVM 접근 권한은 ``id`` 와 ``ls -l /dev/kvm``
명령으로 확인합니다.

.. warning::

   SSH 개인 키는 외부에 공개하거나 Git 저장소에
   업로드하지 않습니다.

작업 세션 유지하기 (tmux)
------------------------------------------------------------

SSH 접속이 끊기면 해당 터미널에서 실행 중이던
작업도 종료될 수 있습니다.

Terraform, Kubespray, Helm을 이용한 구축 작업은
수 분에서 수십 분이 걸리므로 접속이 끊기면 작업이
중간 상태로 남을 수 있습니다.

``tmux`` 는 서버 내부에 터미널 세션을 생성하고
관리하는 도구입니다. SSH 접속이 끊기더라도
세션과 그 안에서 실행 중인 작업을 유지할 수 있습니다.

tmux가 설치되어 있지 않다면 다음 명령으로 설치합니다.

.. code-block:: bash

   sudo apt-get update
   sudo apt-get install -y tmux

새로운 작업 세션을 생성합니다.

.. code-block:: bash

   tmux new -s kit

작업 중 접속이 끊겼다면 서버에 다시 SSH로 접속한 뒤
기존 세션에 연결합니다.

.. code-block:: bash

   tmux attach -t kit

세션을 유지한 상태로 나가려면 ``Ctrl+B`` 를 누른 뒤
``D`` 를 눌러 분리(detach)합니다.

세션의 마지막 셸에서 ``exit`` 또는 ``Ctrl+D`` 를
입력하면 세션이 종료될 수 있으므로 실행 중인 작업이
있을 때는 주의합니다.

시간 동기화와 외부 접속
------------------------------------------------------------

실습 과정에서 시간 동기화에 실패하여 Cloudv ELCAP의
아웃바운드 정책에서 NTP(UDP 123)를 허용했습니다.

호스트 시계를 약 366초 보정한 뒤
``chronyc tracking`` 과 ``chronyc sources -v`` 로
동기화가 유지되는지 확인했습니다.

Git 저장소는 외부 SSH 연결이 제한되어 HTTPS 방식으로
복제했습니다.

다른 환경에서 구축하는 경우 해당 환경의 방화벽 정책과
외부 네트워크 연결 상태를 확인합니다.

설치 도구를 나누는 이유
------------------------------------------------------------

각 구축 도구는 서로 다른 역할을 담당합니다.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - 도구
     - 역할
   * - Terraform
     - VM 및 네트워크 구성
   * - libvirt/KVM
     - 가상 머신 관리 및 실행
   * - Ansible
     - VM 내부 설정 자동화
   * - Kubespray
     - Kubernetes 클러스터 설치
   * - kubectl
     - Kubernetes 자원 관리 및 상태 확인
   * - Helm
     - Kubernetes 기반 OpenStack 서비스 배포
   * - OpenStack CLI
     - OpenStack 자원 관리 및 서비스 검증

Python 가상환경
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Python 가상환경은 도구마다 필요한 Python 패키지를
독립적으로 관리하기 위한 환경입니다.

여기서 말하는 가상환경은 서버 역할을 수행하는
가상 머신(VM)과는 다릅니다.

Kubespray는 ansible-core 2.18.x를 요구하므로
시스템 Python과 분리하여 버전 충돌을 방지하기 위해
가상환경을 사용합니다.

``source`` 는 파일의 내용을 현재 사용 중인 셸에서
실행하는 명령입니다.

``bash activate`` 와 같이 별도의 셸에서 실행하면
변경된 설정이 해당 셸에서만 적용되지만,
``source`` 로 실행하면 현재 셸에 설정이 유지됩니다.

가상환경의 ``activate`` 스크립트는 현재 셸의
``PATH`` 앞에 가상환경의 실행 파일 경로를 추가합니다.

예를 들어 Kubespray 가상환경을 활성화하면
``~/venv-kubespray/bin`` 이 우선적으로 사용됩니다.

이에 따라 ``ansible`` 과 ``pip`` 명령은 시스템에
설치된 도구가 아니라 가상환경 내부의 도구를 실행합니다.

.. code-block:: bash

   source ~/venv-kubespray/bin/activate
   deactivate

프롬프트에 ``(venv-kubespray)`` 가 표시되면
가상환경이 활성화된 상태입니다.

가상환경은 터미널 또는 tmux 창마다 별도로 활성화해야
하며, ``deactivate`` 명령으로 해제합니다.

위 명령은 아래 도구 설치 절차에서 가상환경을 생성한
이후 사용할 수 있습니다.

도구 설치
------------------------------------------------------------

sudo를 사용할 수 있는 ``lab`` 계정에서 설치를
진행합니다.

실습에서는 Kubespray와 OpenStack CLI를 서로 다른
Python 가상환경에 설치했습니다.

기본 패키지 및 가상화 도구 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo apt-get update
   sudo apt-get install -y qemu-kvm libvirt-daemon-system libvirt-clients \
     virtinst bridge-utils genisoimage git make curl unzip jq \
     python3-venv python3-pip

   sudo usermod -aG libvirt,kvm lab

libvirt와 KVM을 sudo 없이 사용할 수 있도록
사용자를 ``libvirt`` 및 ``kvm`` 그룹에 추가합니다.

계정명이 다르면 ``lab`` 을 실제 계정으로 변경합니다.

그룹 변경 사항은 새로운 로그인 세션에 적용되므로
설치 완료 후 다시 로그인합니다.

Terraform 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

실습에서는 Terraform 1.15.9를 사용했습니다.

.. code-block:: bash

   cd /tmp
   curl -fsSLO https://releases.hashicorp.com/terraform/1.15.9/terraform_1.15.9_linux_amd64.zip
   unzip terraform_1.15.9_linux_amd64.zip
   sudo install terraform /usr/local/bin/terraform

kubectl 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

실습에서는 kubectl v1.35.4를 사용했습니다.

.. code-block:: bash

   curl -fsSLO https://dl.k8s.io/release/v1.35.4/bin/linux/amd64/kubectl
   sudo install -m 0755 kubectl /usr/local/bin/kubectl

Helm 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

실습에서는 Helm v3.18.4를 사용했습니다.

.. code-block:: bash

   curl -fsSLO https://get.helm.sh/helm-v3.18.4-linux-amd64.tar.gz
   tar -xzf helm-v3.18.4-linux-amd64.tar.gz
   sudo install linux-amd64/helm /usr/local/bin/helm

Kubespray 및 Ansible 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Kubespray v2.31.0의 소스 코드를 복제한 뒤
전용 Python 가상환경을 생성합니다.

해당 가상환경에서 Kubespray 실행에 필요한 Python
패키지를 설치합니다.

.. code-block:: bash

   cd ~
   git clone --branch v2.31.0 --depth 1 https://github.com/kubernetes-sigs/kubespray.git

   python3 -m venv ~/venv-kubespray
   source ~/venv-kubespray/bin/activate
   pip install -U pip
   pip install -r ~/kubespray/requirements.txt
   deactivate

OpenStack CLI 설치
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

OpenStack CLI는 Kubespray와 독립된 Python 가상환경에
설치합니다.

실습에서는 python-openstackclient 10.5.0을
사용했습니다.

.. code-block:: bash

   python3 -m venv ~/venv-openstack
   source ~/venv-openstack/bin/activate
   pip install python-openstackclient==10.5.0
   deactivate

설치 결과 확인
------------------------------------------------------------

설치 완료 후 다시 로그인하여 그룹 변경 사항을
적용합니다.

다음 명령을 실행하여 각 도구의 버전과 사용자 권한,
libvirt의 동작 상태를 확인합니다.

.. code-block:: bash

   terraform version
   kubectl version --client
   helm version --short

   source ~/venv-kubespray/bin/activate
   ansible --version | head -1
   deactivate

   source ~/venv-openstack/bin/activate
   openstack --version
   deactivate

   git -C ~/kubespray describe --tags
   groups
   virsh -c qemu:///system list --all
   virsh list --all

실습에서는 설치 후 점검 항목 13개를 통과했습니다.

주요 확인 항목은 다음과 같습니다.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - 확인 항목
     - 정상 결과
   * - Terraform
     - 1.15.9 버전 출력
   * - kubectl
     - v1.35.4 버전 출력
   * - Helm
     - v3.18.4 버전 출력
   * - Ansible
     - Kubespray 가상환경에서 정상 실행
   * - OpenStack CLI
     - OpenStack 가상환경에서 정상 실행
   * - Kubespray
     - v2.31.0 태그 확인
   * - 사용자 그룹
     - libvirt 및 kvm 그룹 확인
   * - libvirt
     - sudo 없이 VM 목록 조회 가능

다음 단계로 넘어가기 전
------------------------------------------------------------

다음 조건이 충족되었는지 확인합니다.

* Ubuntu 호스트의 하드웨어 가상화 기능 확인
* SSH 접속 및 sudo 권한 확인
* VM 접속에 사용할 SSH 키 생성
* 시간 동기화 및 외부 네트워크 연결 확인
* 구축에 필요한 도구 설치 및 버전 확인
* libvirt 및 kvm 그룹 적용 확인
* sudo 없이 libvirt VM 목록 조회 가능
* Python 가상환경 정상 동작 확인

``virsh`` 는 libvirt가 관리하는 VM을 조회하고
관리하는 도구입니다.

첫 구축이라면 VM 목록이 비어 있을 수 있습니다.
기존 VM이 확인되면 해당 자원의 용도를 파악한 뒤
실습 환경을 선택합니다.

위 조건을 모두 확인한 뒤
:doc:`ch1_terraform_vm` 단계로 진행합니다.
