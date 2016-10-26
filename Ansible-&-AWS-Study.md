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

[Elastic IP]
Elastic IP: AWS에서 제공하는 고정 공인 IP이다. EC2를 생성하면 공인 IP가 할당되지만 인스턴스가 실행되는 동안에만 유효하며, 인스턴스가 종료되면 IP는 반납되고 재 실행시 다른 IP를 할당받는다. Elastic IP는 이를 위해 존재한다. (유료 서비스)

[Key Pair]
Key Pair: AWS 이용자가, 생성한 EC2에 접속하기 위해 사용하는 암호화된 파일이다. 보통 .pem 형식으로 되어 있으며, 기본적으로 AWS는 보안을 위해 ID/PW가 아닌 RSA Value인 Key Pair를 권장한다.
Key Pair Name: 사용하고 싶은 키 쌍 이름을 설정합니다. (임의로 설정 가능)

[AMI]
AMI: EC2 인스턴스를 생성하기 위한 기본파일이다. AWS에서는 빈 EC2 즉 Baremetal 형태의 노드에 직접 OS를 설치할 수 없다. 그렇기 때문에 미리 OS가 설치된 AMI를 이용하여 EC2를 생성하게 된다. AMI는 단순히 OS뿐만 아니라 각종 서버 기능에 필요한 어플리케이션, 데이터베이스, 방화벽 등의 네트워크 솔루션과 각종 비지니스 솔루션도 함께 설치 가능하다. (Dependency AMI)
또한 AMI는 설치 및 설정이 완료된 EC2 인스턴스를 신속하게 생성해야 할 때, Auto Scaling 등으로 자동화 할 때, EC2 인스턴스를 다른 Region으로 이전해야 할 때, 상용 솔루션을 사용해야 할 때 사용합니다.
AMI Market Place: Apple의 Appstore와 같이 AWS에도 AMI를 사고 팔 수 있는 장소이다. 대부분 OS만 설치된 AMI는 무료이고 다른 기능이 추가될 수록 비용이 증가하는 형태이다.

[IAM]
Access key & Secret Access Key: AWS API와 Third Party툴을 사용할 때 필요한 인증 수단이다. AWS의 모든 리소스는 IAM키를 통해 API로 제어 가능하므로 해당 키는 매우 중요하다.

[CloudWatch]
CloudWatch: AWS 리소스의 상태를 모니터링 하는 서비스입니다. 모니터링 뿐만 아니라 측정치와 연계하여 다양한 액션을 할 수 있습니다.
모니터링 뿐만 아니라 측정하는 서비스인 Metric과 연계하여 다양한 행동을 취할 수 있다.
EC2 인스턴스가 이상이 있을 경우 알림을 받고자 할때, 사용량이 급증했을 때 자동으로 Auto scaling을 하고 Elastic Load Balancing을 구축할 때 사용합니다.
CloudWatch에서는 AWS 리소스의 특징에 따라 다양한 값들을 모니터링 할 수 있습니다. 주로 (ELB: 요청 수 및 지연시간 모니터링 가능합니다. RDS: CPU 사용률, DB 연결 수, 사용 가능한 메모리 및 스토리지 공간, 읽기 / 쓰기 지연 시간등을 모니터링 할 수 있습니다. DynamoDB: 테이블 인덱스와 로컬 보조 인덱스에서 소모한 읽기/쓰기 용량 유닛, 스캔, 쿼리, 아이템 추가 및 수정, 아이템 삭제를 모니터링할 수 있습니다. ElastiCache: CPU 사용률, 데이터 읽기/쓰기, 네트워크 사용량, 캐시엔진의 각 명령어 사용량등을 모니터링 할 수 있습니다. SNS: 게시(Published, Delivered) 메세지 수 등을 모니터링 할 수 있습니다. SQS: 전송(Send) 및 수신(Received) 된 메세지 수 등을 모니터링 할 수 있습니다. )

[S3]
S3: 인터넷 스토리지 서비스입니다. 용량과 관계없이 파일을 저장할 수 있고 웹(HTTP)에서 파일에 접근할 수 있습니다.
S3는 성능과 비용에 있어, EC2와 EBS를 통해 파일을 저장한다는 것은 많은 비용과 노력이 요구됩니다. 하지만 S3는 저장 용량이 무한대이고, 파일 저장이 최적화되어 있기 때문에 용량을 추가하거나 성능을 높이는 작업을 하지 않아도 됩니다. S3는 흔히 보는 웹하드와 비슷한 형태이지만 ActiveX 같은 추가적인 플러그인의 필요없이 http 프로토콜로 업로드/다운로드를 구현합니다.
(객체: S3에 데이터가 저장되는 최소 단위 , 버킷: S3에서 생성할 수 있는 최상위 디렉토리이며 Region 별로 생성해야 합니다. )

[CloudFront]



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
