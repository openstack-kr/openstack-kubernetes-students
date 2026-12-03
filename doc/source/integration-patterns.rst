================
통합 패턴
================

OpenStack과 Kubernetes를 결합하는 두 가지 방향을 다룹니다.

* Kubernetes on OpenStack:
  OpenStack이 제공하는 VM 위에 Kubernetes를 구축합니다.
* OpenStack on Kubernetes:
  Kubernetes 위에 OpenStack 서비스를 배포합니다.

구성 예시
---------

아래는 베어메탈 서버를 기반으로 두 환경을 독립적으로 구축하는 예시입니다.

.. code-block:: text

   Kubernetes on OpenStack
   -----------------------

   베어메탈 서버
       |
       | Kolla-Ansible
       v
   OpenStack
       |
       | Terraform: 기반 네트워크 등 준비
       | Cluster API + CAPO: 노드 VM 생성·관리
       v
   VM 위의 Kubernetes
       |
       v
   테스트 애플리케이션


   OpenStack on Kubernetes
   -----------------------

   베어메탈 서버
       |
       | Terraform + libvirt: 노드 VM 4대 생성
       v
   노드 VM
       |
       | Ansible + Kubespray: Kubernetes 구축
       v
   Kubernetes
       |
       | OpenStack-Helm
       v
   OpenStack
       |
       v
   테스트용 VM

.. note::

   Terraform과 CAPO의 자원 관리 범위는 중복되지 않도록 정합니다.
   Cluster API와 CAPO를 실행할 관리용 Kubernetes는 별도로 필요합니다.

문서 범위
---------

두 패턴은 개요와 실습 환경 → 사전 준비 → 단계별 구축·검증 →
문제 해결 → 버전·검증 한계·참고 자료 순서로 읽습니다.
각 단계의 기술과 실제 수행 범위가 다르므로 단계 수까지 맞추지는 않습니다.

* OpenStack on Kubernetes: 수동 구축과 Lab Kit 자동 구축 가이드
* Kubernetes on OpenStack: 수동 구축 가이드와 별도 자동화 코드 안내

수동 구축에서도 Terraform, Ansible, CAPO 같은 자동화 도구를 사용합니다.
단계별 도구 사용, 전체 절차를 연결한 키트 구현, 반복 구축 성공은
구분하여 기록합니다.

.. warning::

   두 패턴은 독립된 실습 환경을 전제로 합니다.
   Kubernetes on OpenStack의 Kolla-Ansible 구축 절차는 호스트 libvirt 서비스를 중지하지만,
   OpenStack on Kubernetes의 노드 VM은 그 서비스를 사용합니다. OpenStack on Kubernetes VM이 실행 중인 서버에
   Kubernetes on OpenStack의 서비스 중지 명령을 그대로 적용하지 않습니다.

상세 가이드
-----------

.. toctree::
   :maxdepth: 4

   openstack-on-kubernetes/index
   kubernetes-on-openstack/index
