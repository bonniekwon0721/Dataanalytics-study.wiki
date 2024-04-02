# Anaconda 가상환경 1 - 앞으로 자주 쓸 명령어

## 핵심 요약 명령어

### conda 가상환경 생성

conda create -name my_venv python=3.8

### conda 가상환경 활성화

conda activate my_venv

### conda 가상환경 비활성화

conda deactivate

### conda 가상환경 삭제

conda env remove --name my_ venv

### conda 가상환경 리스트 확인

conda env list

### conda 패키지 설치 (초반 필수 패키지)

conda install -y jupyter ipykernel pandas matplotlib seaborn xird openpyx|

# Anaconda 가상환경 2 - 생성 및 활성화

- conda create -n 컴퓨터이름 python=3.x 버전

```powershell
conda create -n my_venv python=3.8
```

: 이렇게 하면 3.8 버전 파이썬이 설치된다.

- 설치한 가상환경 my_venv 확인하기

```powershell
conda activate my_venv
```

- 원래 컴퓨터로 가기

```powershell
conda deactivate
```

# Anaconda 가상환경 3 - 목록 확인 및 삭제

### 가상환경 리스트 확인

```powershell
conda env list
```

### 가상환경 삭제

```powershell
conda env remove -n my_venv # my_venv 는 가상환경 이름
```

# Anaconda 가상환경 4 - 패키지 설치

```powershell
conda install ipython
```

### 아까 설치한 ipython 들어가기

```powershell
ipython
```

### ipython 나오기

```powershell
exit()
```

# Anaconda 가상환경 5 - 수업용 가상환경 설정

### 주피터노트북이랑 ipykernel 설치하기

```powershell
conda install -y jupyter ipykernel
```

### 주피터 노트북 실행해보기

```powershell
jupyter notebook
```

이때에 크롬에 해당 창이 뜬다.

http://localhost:8888/tree

이 창은 File > Shut Down 눌러서 종료해야 한다.

앞으로의 수업은 모두 ‘ds-study’라는 가상환경으로 진행 예정.

# Jupyter notebook 실행 1 - Chrome 웹 브라우저

### my_ws 가상환경에서 작업경로로 진입

```powershell
cd Documents/my_ws
```

### 특정 경로에서 부모 경로로 빠져나오기

```powershell
cd ....cd
```

### 터미널에서 주피터 노트북 들어가기

```powershell
jupyter notebook # 꼭 작업폴더에 들어가서 실행하기
```

>> 그다음 ‘New’버튼 눌러서 ‘Notebook’새로 열기

### 주피터 노트북은 ‘Shutdown’으로 꼭 꺼야 백그라운드에서 계속 돌아가지 않는다.

# Jupyter notebook 실행 2 - VScode

### ds_study 가상환경에서 Visual Studio Code 들어가기

```powershell
code .
```

### 커널은 꼭 ds_study 선택하기

# Jupyter notebook 실행 총 정리

수업 준비 루틴!

- 터미널 실행
- conda activate ds_study 실행
- cd Documents/my_ws 이동
- 해당 위치에서 jupyter notebook 또는 code . 실행
- 또는 colab 에서 jupyter notetook 실행
- 강의마다 사용하는 프로그램이 다를 수 있습니다.
- 셋 중 아무거나 사용해도 상관 없습니다.
- 본인이 익숙하고 편한 것으로 먼저 시작해보세요 :)

---

*Studied from 제로베이스 데이터 스쿨*