# Stretch Cat Assets

Stretch Cat Windows 앱이 백그라운드에서 내려받는 공개 애니메이션 자산 저장소입니다.

## 배포 규칙

- 실제 바이너리는 Git 이력이 아니라 버전이 고정된 GitHub Release asset으로 배포합니다.
- 파일명은 앱의 운동 ID와 일치해야 합니다. 예: `seated_side_stretch.webp`.
- 앱은 GitHub Release API의 SHA-256 digest와 파일 크기를 확인한 뒤 Application Support 캐시에 저장합니다.
- 다운로드한 파일은 이미지로만 디코딩하며 코드로 실행하지 않습니다.
- 네트워크가 끊겨도 이미 검증된 캐시 또는 앱에 포함된 기본 애니메이션을 재생합니다.

현재 자산 목록은 [`catalog.json`](catalog.json)에 기록합니다.

첫 팩은 앉아서 하는 동작 4개와 가끔 자리를 벗어나는 걷기 1개로 구성됩니다.

## 저작권

캐릭터와 애니메이션의 저작권은 저장소 소유자에게 있습니다. 공개 다운로드는 Stretch Cat 앱 실행을 위한 것이며 별도의 재사용 라이선스를 부여하지 않습니다.
