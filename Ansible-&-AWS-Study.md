용어 정리

[EC2 and EBS]
ami: ami-b83c0aa5 = AWS에서 AMI를 설정할 때, Linux의 경우 Kernel ID가 필요하다. ami-b83c0aa5는 ubuntu 14.04 LTS

IAM = AWS를 Console에서 접근하고자 할 때 필요한 Key

EC2 = AWS에서 취급하는 Virtual Compute Instance

EBS = Elastic Block Store로써 EC2에 장착하여 사용할 수 있는 가상 저장 장치 인스턴스 저장소를 Root 장치로 사용하는 EC2 인스턴스가 아닌 경
우, 최초의 EBS에 장착된 EC2는 EBS를 Root 장치로 사용하게 된다. (Instace Storage를 Root 장치로 사용하는 EC2 인스턴스는 Stop 기능이 없다. Restart or Terminate만 가능하다.)

Placement Group: 물리적으로 인접한 곳에 EC2 인스턴스를 생성하여 네트워크 퍼포먼스를 극대화 한다. (단 10Gbps 네트워크를 사용하기에 EC2 인스턴
스도 10Gbps 유형을 선택해야하는 제한이 있다. EC2를 생성할 때만 Placement Group을 설정할 수 있다. 생성된 이후에는 불가능)

Bundle Instance: 인스턴스 스토리지를 Root 장치로 사용하는 Window EC2의 인스턴스의 내용을 S3 버킷에 저장하는 기능)

Network Interface: ENI(Elastic Network Interface)를 생성하고 EC2에 장착한다. (EC2 인스턴스의 여러개의 ENI 장착 가능하고, 유동적으로 추가 및 제거 가능, 주로 EC2 인스턴스가 속하지 않은 다른 VPC와 통신을 하고 싶을 때 사용된다. 즉 공개망 사설망을 함께 연결하고 싶을 때, EC2 인스턴스에서 대역폭이 다른 네트워크를 2개 가지고 싶을 때 사용한다.)

[Security Group]
Inbound: 외부에서 EC2 인스턴스로 들어오는 트래픽입니다. ( ssh, http, icmp, etc...)
Outbound: EC2 인스턴스에서 외부로 나가는 트래픽입니다. EC2 인스턴스 안에서 인터넷을 사용할 경우 Outbound를 할 수 있다.
Type: Protocol 형태이다. (TCP, UDP, ICMP, etc...)
Port, Port Range: 포트 번호와 범위 지정이다. TCP,UDP는 0~65535의 포트를 사용하고 ICMP의 경우 Port번호를 사용하지 않는다.
Source/Destination: 연결 혹은 접속 가능한 IP 대역을 뜻함. Inbound의 경우 Source, Outbound의 경우 Destination이다. 위에는 

--
Ansible에서 AWS를 컨트롤 하기 위해서는 IAM Key를 이용한다.

AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY

이 2가지 키를 Ansible에서 Access해서 AWS 사용자를 식별하고, 승인을 받을 수 있다.

http://docs.aws.amazon.com/ko_kr/IAM/latest/UserGuide/id_credentials_access-keys.html
현재 AWS에서 IAM Key를 생성,추가,삭제 하는 법에 대해서 Guide 되어있다.


IAM 키를 가지고 ec2 인스턴스를 생성 할 수 있는데, Ansible의 Template 언어인 YAML 형태의 Example은
http://docs.ansible.com/ansible/ec2_module.html 에서 소개하고 있다.

https://aws.amazon.com/ko/blogs/apn/getting-started-with-ansible-and-dynamic-amazon-ec2-inventory-management/
에서는 Dynamic하게 amazon ec2를 컨트롤 하는 방법에 대해서 소개하고 있다.


--
