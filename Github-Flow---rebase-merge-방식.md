### **1. 메인 브랜치 설정**
- 메인 브랜치는 보통 `main`입니다.
- 모든 배포 가능한 코드가 여기에 저장됩니다.

```bash
git checkout main
git pull origin main
```

---

### **2. 새 작업 브랜치 생성**
- 작업할 기능이나 버그 수정에 대해 **새로운 브랜치**를 만듭니다.
- 브랜치 이름은 작업 내용을 명확히 나타내도록 작성합니다.

```bash
git checkout -b feature/my-new-feature
```

---

### **3. 브랜치에서 작업**
- 새로운 기능이나 버그 수정을 완료합니다.
- 작업이 완료되면 변경 사항을 커밋합니다.

```bash
# 작업 파일 수정
git add .
git commit -m "Add new feature"
```

---

### **4. 원격 브랜치에 푸시**
- 로컬 브랜치를 원격 저장소로 푸시합니다.

```bash
git push -u origin feature/my-new-feature
```

---

### **5. Pull Request 생성**
- GitHub에서 `feature/my-new-feature` 브랜치에 대해 PR을 생성합니다.
- 이 과정에서 다음을 검토합니다:
  - 변경 내용
  - 테스트 결과 (CI/CD)
  - 리뷰(혼자 작업 시 건너뛰어도 됨)

---

### **6. PR 병합 전 rebase 수행**
- 메인 브랜치의 최신 상태를 기반으로 작업 브랜치를 재배치합니다.
- 이 과정에서 **충돌**이 발생할 수 있으며, 충돌을 해결하고 커밋을 정리합니다.

```bash
# 메인 브랜치 최신 상태를 가져옵니다.
git checkout main
git pull origin main

# 작업 브랜치로 돌아가 재배치합니다.
git checkout feature/my-new-feature
git rebase main
```

#### **충돌이 발생한 경우:**
1. 충돌난 파일을 수정합니다.
2. 수정 후 아래 명령어를 실행합니다:
   ```bash
   git add .
   git rebase --continue
   ```

#### **rebase가 완료되면:**
- 강제로 푸시(`force push`)해야 합니다.
```bash
git push --force
```

---

### **7. PR 병합**
- GitHub에서 PR을 **rebase and merge** 옵션으로 병합합니다.
- GitHub 웹 인터페이스에서:
  - PR 페이지로 이동.
  - **"Rebase and Merge"** 버튼 클릭.
  - 병합 메시지 입력 후 병합 완료.

---

### **8. 브랜치 삭제**
- 병합이 완료된 브랜치는 더 이상 필요 없으므로 삭제합니다.

```bash
# 로컬 브랜치 삭제
git branch -d feature/my-new-feature

# 원격 브랜치 삭제
git push origin --delete feature/my-new-feature
```

---

### **9. 메인 브랜치로 돌아와 최신 상태 유지**
- 병합 후 메인 브랜치를 최신 상태로 유지합니다.

```bash
git checkout main
git pull origin main
```

---

### **전체 흐름 요약**
1. 메인 브랜치에서 새로운 작업 브랜치 생성.
2. 작업 브랜치에서 기능 구현 후 커밋.
3. 작업 브랜치를 원격 저장소로 푸시하고 PR 생성.
4. 메인 브랜치 최신 상태를 기반으로 작업 브랜치를 **rebase**.
5. GitHub에서 **Rebase and Merge**로 PR 병합.
6. 병합 후 작업 브랜치 삭제 및 메인 브랜치 최신화.