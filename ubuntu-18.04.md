우분투에 cuda 설치 하는 방법을 알려주는 인터넷 글들이 많았지만 하나도 소용이 없어서 기록하는 글 

 ## ubuntu는 nvidia 드라이버 및 나머지 장치 드라이버들 버전을 자동으로 맞춰준다.
 sudo ubuntu-drivers autoinstall 

 ## nvidia 설치 확인 및 버전 확인
 nvidia-smi

 ## ubuntu는 cuda 버전을 자동으로 맞춰준다.
 sudo apt install nvidia-cuda-tookit

 ## cuda 컴파일
 nvcc 파일명.cu 