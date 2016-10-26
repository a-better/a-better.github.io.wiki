용어 정리
ami: ami-b83c0aa5 = AWS에서 AMI를 설정할 때, Linux의 경우 Kernel ID가 필요하다. ami-b83c0aa5는 ubuntu 14.04 LTS
IAM = AWS를 Console에서 접근하고자 할 때 필요한 Key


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
