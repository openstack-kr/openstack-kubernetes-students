=========
기초 개념
=========

이 장은 서버 가상화에서 시작해 OpenStack과 Kubernetes의 역할,
두 시스템을 연결하는 방법과 실습 도구의 역할을 설명합니다.
처음 읽는 경우 아래 순서대로 읽으면 두 통합 패턴의 수동 구축과
Lab Kit 자동 구축 가이드에서 사용하는 용어를 이해하는 데 도움이 됩니다.

OpenStack에서는 인스턴스·네트워크·볼륨 같은 클라우드 자원을 다루고,
Kubernetes에서는 Pod와 Service 같은 컨테이너 실행 자원을 다룹니다.
이 문서는 Kubernetes 위에 OpenStack을 배포하는 구조와
OpenStack VM 위에 Kubernetes를 구축하는 구조를 함께 다룹니다.

.. toctree::
   :maxdepth: 1

   vm-vs-container
   openstack-fundamentals
   kubernetes-fundamentals
   helm
   bridging-concepts
   kubernetes-csi
   lab-kit-tools

기초 개념을 읽은 뒤 :doc:`/integration-patterns` 에서 구축 방향을 선택합니다.

* :doc:`OpenStack on Kubernetes 수동 구축
  </openstack-on-kubernetes/manual/index>`
* :doc:`OpenStack on Kubernetes Lab Kit 자동 구축
  </openstack-on-kubernetes/kit/index>`
* :doc:`Kubernetes on OpenStack 수동 구축
  </kubernetes-on-openstack/manual/index>`
