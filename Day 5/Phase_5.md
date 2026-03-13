# Phase 5: 파일 전송 및 시스템 관리 (File Transfer)

Phase 5에서는 장비의 OS 이미지를 업로드(Upgrade)하거나, 설정 백업 파일을 로컬 PC로 가져오는 등 파일 시스템 관리 자동화를 학습합니다. 특히 대규모 네트워크 환경에서 수백 대의 장비 OS 버전을 일관되게 관리할 때 이 기술이 핵심적으로 사용됩니다.

Netmiko는 내부적으로 SCP(Secure Copy) 프로토콜을 사용하여 빠르고 안전한 파일 전송을 지원합니다.

## 1. 사전 준비 (Prerequisites)

파일 전송 실습을 위해서는 파이썬 환경과 GNS3 장비 양쪽에서 추가 설정이 필요합니다.

**파이썬 환경 (라이브러리 설치)**

Netmiko의 파일 전송 기능을 사용하려면 `scp` 라이브러리가 설치되어 있어야 합니다.

```bash
pip install scp
```

**R1 라우터 설정 (SCP 서버 활성화)**

Cisco 장비에서 SCP 전송을 수락하도록 설정해야 합니다.

```ios
conf t
! SCP 서버 활성화
ip scp server enable
! AAA 인증 설정 (SCP 연동에 필수)
aaa new-model
aaa authentication login default local
aaa authorization exec default local
end
```

## 2. 핵심 메서드: `file_transfer()`

Netmiko의 `file_transfer()`는 매우 지능적인 메서드입니다. 단순히 파일을 복사하는 것을 넘어 아래와 같은 과정을 원클릭으로 처리합니다.

1. 장치에 파일이 이미 존재하는지 확인.
2. 공간이 충분한지 확인.
3. 파일 전송 진행.
4. 전송 후 MD5/SHA 해시값을 비교하여 파일 무결성 검증.

## 3. 단계별 실습 예제

### 예제 5.1: 로컬 파일을 장치로 업로드하기

실습을 위해 현재 폴더에 `test_image.bin`이라는 가짜(Dummy) 파일을 하나 만들고, 이를 R1의 `flash:` 메모리로 전송해 보겠습니다.

```python
from netmiko import ConnectHandler, file_transfer

# 장치 정보
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

# 전송 설정
source_file = 'test_image.bin'    # 로컬에 있는 파일
dest_file = 'test_image.bin'      # 장치에 저장될 이름
file_system = 'flash:'            # 대상 파일 시스템

with ConnectHandler(**cisco_router) as net_connect:
    print(f"'{source_file}' 전송 및 무결성 검증 시작...")
    
    # file_transfer 호출
    transfer_results = file_transfer(
        net_connect,
        source_file=source_file,
        dest_file=dest_file,
        file_system=file_system,
        direction='put', # put: 업로드, get: 다운로드
        overwrite_file=True,  # 기존 파일이 있으면 덮어쓰기
    )
    
    print("-" * 50)
    print("전송 결과 요약:")
    for key, value in transfer_results.items():
        print(f"{key}: {value}")
    print("-" * 50)

    # 전송 성공 여부에 따른 로직 처리
    if transfer_results['file_verified']:
        print("전송 및 해시 검증 성공!")
    else:
        print("전송 실패 또는 파일이 손상되었습니다.")
```

### 예제 5.2: 장치에서 파일 가져오기 (백업 자동화)

장치에 있는 running-config를 파일 형태로 로컬 PC에 다운로드하는 시나리오입니다.

```python
from netmiko import ConnectHandler, file_transfer

# ... 장치 정보 생략 ...

with ConnectHandler(**cisco_router) as net_connect:
    # 1. 먼저 장치 내부에서 running-config를 파일로 복사
    net_connect.send_command("copy running-config flash:backup_cfg.txt", expect_string=r'confirm')
    net_connect.send_command("\n") # 엔터 입력

    print("장치로부터 백업 파일을 다운로드 중...")
    
    # 2. file_transfer를 'get' 방향으로 사용
    backup_results = file_transfer(
        net_connect,
        source_file='backup_cfg.txt',
        dest_file='R1_backup_cfg.txt',
        file_system='flash:',
        direction='get',
    )
    
    if backup_results['file_exists']:
        print(f"백업 완료: {backup_results['dest_file']}")
```

## 4. 핵심 학습 포인트 

- **무결성 검증의 중요성**: 네트워크 장비의 OS 이미지는 용량이 크기 때문에 전송 중 깨질 확률이 있습니다. `file_transfer`가 제공하는 MD5 해시 체크 기능의 중요성을 강조합니다.
- **SCP 프로토콜 이해**: TFTP나 FTP보다 보안성이 뛰어나고 빠른 SCP의 장점을 이해합니다.
- **자동화의 효용성**: 수십 대의 라우터를 수동으로 업그레이드할 때 발생하는 실수(잘못된 파일 전송 등)를 어떻게 방지할 수 있는지 토론합니다.