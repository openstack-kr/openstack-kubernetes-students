Kubernetes on OpenStack
=======================

Kubernetes on OpenStack(Kubernetes on OpenStack)은 OpenStack이 제공하는 가상 머신
인프라 위에 Kubernetes 클러스터를 구축하고 운영하는 방식입니다.

OpenStack은 가상 머신, 네트워크, 이미지 등의 인프라 자원을
제공하며, Kubernetes는 이러한 가상 머신 위에서 컨테이너
애플리케이션을 배포하고 관리합니다.

이 문서에서는 단일 베어메탈 서버에 OpenStack을 구축한 뒤,
Cluster API와 CAPO를 이용하여 Kubernetes 클러스터를
생성하는 과정을 설명합니다.

문서 범위
---------

이 사이트의 Kubernetes on OpenStack 가이드는 단계별 수동 구축 기록을 제공합니다.
Kolla-Ansible, Terraform, Cluster API와 CAPO가 개별 작업을 자동화하므로
수동 구축을 자동화 도구가 없는 방식으로 해석하지 않습니다.

별도 구현 저장소에는 ``k8s-on-openstack/`` 자동화 코드도 있습니다.
코드의 존재가 새 서버에서의 전체 구축·초기화·재구축 성공을
뜻하지는 않습니다. 실행 방법과 검증 범위는 사용하려는 커밋의
README와 실제 실행 로그를 함께 확인합니다.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - 문서
     - 내용
     - 이런 때 읽으세요
   * - :doc:`수동 구축 <manual/index>`
     - 단계별 설정·명령, 구축 결과와 문제 해결 기록
     - 구성 요소의 역할과 직접 구축하는 절차를 이해할 때
   * - `Kubernetes on OpenStack 자동화 코드 및 README
       <https://github.com/mayura13/openstack_project/tree/33f7476a76dccdf432f496fd326489e84b35fbb9/k8s-on-openstack>`_
     - 별도 저장소의 단계별 자동화 구현과 검증 범위
     - 자동화 코드를 수동 구축 기록과 대조할 때

.. toctree::
   :maxdepth: 2

   manual/index
