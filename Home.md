## 개요

취미용 가정 인프라 구축 일지.  
시간 날 때마다 작업할 예정. (요즘은 바빠서 모르겠음)

README에 적는 대신, 여기에 작업 일지를 적을 예정.  
여기에 쓴 내용은 어차피 notion에도 똑같이 올릴 생각.

인프라 구성 설정 파일은 이 레포지토리에 계속 추가한다.

## 가용 하드웨어 자원
### 실제 투입 자원 (2025.06.27 기준)
- Chatreey T9H, T10 / SOYO M4 PRO 각 1대
    - 모두 N150, 16GB, 512GB. 비용 문제로 미니 PC가 최선.
    - 아쉽게도 BMC 칩셋이 없음. IPMI 설정 불가.
    - 대신 Spec 상 WOL은 가능한 것으로 보임. 원격 부팅이라도 가능해서 다행이라고 생각.
- Cisco C3560CG-8TC-S
    - 1Gbps 포트 8개 + 업링크용 1Gbps RJ45 / SFF 2쌍
    - L3 스위치로, 동적 라우팅 프로토콜 지원 및 VLAN 기능 제공. (연구실에서 쓰고 싶어도 못썼던 기능 써볼 수 있게 됨.)
    - 이걸 이용해서 실습 네트워크 구성 예정.
- Cisco C2960X-24포트
    - HPE iLo + 추후의 NIC 추가 고려 시 포트 수 부족 발생. 이로 인해 24포트 L2 스위치 요구. (동일한 포트 수의 L3 스위치는 비싸서 못쓴다.)
    - 이로 인해 L2 스위치로 VLAN 내부 통신 알아서 돌리고, VLAN 간 통신은 L3 스위치로 올라가서 통신하도록 구성.
- HPE ML110 Gen 9
    - 2025.05.03 중고로 매입. 3TB HDD 추가로 받음.
    - CPU E5-2560v4 or E5-2530Lv3으로 CPU 갈아끼우고, RAM을 DDR4 32GB ECC/REG * 2로 업그레이드 예정
    - Proxmox로 적절히 분할해서, 일부는 K8S에 넣고 일부는 관제/모니터링 목적으로 활용할 것임. (Grafana, KeyClock, Vault 등)
    - 이걸 도입하면서 MiniPC는 온전히 Worker로만 쓸 수 있게 되었음.
- Lenovo ThinkCentre M700
    - 2025.05.08 중고나라에서 획득
    - i5-6500, 16GB, SSD 256GB, HHD 1TB
    - 들여온 목적은 2개
        - Asus RT-82U를 간이 NFS로 두는게 싫었기 때문 + 말 그대로 "공유기"이기 떄문에 커스터마이징 한계 존재. 뭘 깔려고 해도 성능 문제 + 깔기 어려움
        - ML110이 생각보다 시끄러움; 버티려면 버티긴 하겠는데, 종종 끄긴 해야할 듯.
    - 스토리지가 짱짱해서, Registry나 Harbor를 올려서 프라이빗 이미지 서버로 활용해도 좋을 것으로 보임.
    - ML110이 꺼졌을 때 관리용으로 쓸 서버로 사용해도 괜찮을 것 같음.
- HPE DL380p Gen8
    - 2025.05.10 중고나라에서 획득
    - E5-2690 듀얼코어, 48GB, SSD 800G(Intel S3610) + SSD 960G(삼성 PM883)
    - 서버 노드를 직접 다뤄보는 경험이 필요하다고 생각했는데, 진짜 저렴한 가격으로 중고 매물로 등장해서 가져옴.
    - 해당 매물을 가져오면서 OpenStack 실습도 가능할 것으로 보이긴 함.
    - 2U이긴 한데, 쿨러 시끄러움 + 전력 문제로 24/7 켜놓는 건 불가능. 필요할 때만 켜서 쓰는 정도로 해야할 듯 함.
- Raspberry Pi 4 Model B
    - NAT 처리 목적으로 활용.

### 예비용
- ASUS RT-82U + Merlin Firmware
    - WD Passport를 USB에 물려서 NFS 서버로 써먹기 위함. (적용 완료; [문서](https://github.com/tori209/Home-Private-Infra/wiki/2025.04.26:-ASUS-%EA%B3%B5%EC%9C%A0%EA%B8%B0%EB%A5%BC-NFS-%EC%84%9C%EB%B2%84%EB%A1%9C-%ED%99%9C%EC%9A%A9) 참고.)
    - ~나중에 쿠버네티스 NFS 프로비저너 물려서 Storage로 써먹을 예정~
    - 2025.05.08 수정: Lenovo ThinkCentre M700을 업어와서 스토리지로 안돌려도 됨. 가능하면 제외할 예정.
    - [Cisco C3560CG 8포트 제품](https://github.com/tori209/Home-Private-Infra/wiki/2025.04.27:-%EC%8A%A4%EC%9C%84%EC%B9%98-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A7%91)도 있어서 실습 네트워크에서 진짜로 제외해도 될 것으로 보임.
    - 장비 모으다 보니 규모가 커져서 4포트 뿐인 이 제품을 쓰기 힘들어진 점도 있음.

## 목표
- WOL 설정으로 원격 부팅
- Ansible, Terraform을 통한 인프라 구성 자동화
- Kubespray 활용 K8S 클러스터 구축, Cilium CNI 활용.
  - Istio Integration을 하던가, CNI 변경하던가.
  - ~주력으로 쓰던게 Cilium이라 이걸 쓸 생각인데, 만약 OS를 RHEL 계열(9.5가 Kernel 5.14 제공)로 바꾼다면 kube-proxy-free가 무력화될 가능성 매우 높음.~ 
    - ~ChatGPT가 근거여서 직접 테스트가 필요함. (이거 때문에 Cilium 쓰는 건데...)~
    - (2025.04.28 추가) Cilium Docs 확인 결과, RHEL 9.5에서 해당 기능 활용 가능. 이는 RHEL 9.5가 eBPF 기능에 한하여 커널 6.8의 기능을 가져왔기 때문.
- Jenkins, ArgoCD 등 CI/CD 추가
- Prometheus, Grafana 얹어서 모니터링 추가.

## 안할 것
- 자원 추가 확보나 실제 서버 장비 구하기 전까지는 무조건 보류해야 할 대상들.
1. ~Proxmox 등 Hypervisor를 활용한 가상화~ / OpenShift 및 Openstack
    - N150은 4코어 4스레드. 자원 부족해서 시도만 가능할 것으로 추정.
    - 올림픽 정신으로 시도만 해보겠다면 뭐... 근데 배보다 배꼽이 더 클 것 같음. AWS에서 해보던가.
        - 나중에 Public-Private Cloud 통합 실험을 진행해볼까?
    - (2025.05.07 수정): ML110을 얻어서 CPU 교체 후 Proxmox 적용 가능할 것으로 보임.
2. Ceph 스토리지
    - 마찬가지로 자원 문제. 스토리지로 굴릴 PC가 없다.
    - 다만, NFS를 배제해도 되고, 굳이 MinIO 같은 다른 Storage 서비스를 얹을 필요성도 줄어드니 기회만 있다면 구성하고 싶다.

