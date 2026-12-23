# getx_starter_kit

GetX로 Flutter 앱을 시작할 때 화면마다 반복되는 코드를 공통 클래스로 묶은 패키지입니다.

## 구성

| 클래스 | 하는 일 |
|---|---|
| `BaseView` | 로딩 화면, 키보드 내리기, 화면 틀. `appBar`와 `body`만 만들면 됨 |
| `BaseController` | 상태 변경, `runWithLoading`으로 로딩과 연타 방지 |
| `BaseBinding` | Controller · Repository 등록 |
| `PageState` · `PageStateBuilder` | 로딩 · 성공 · 실패 · 빈 화면 전환 |

API 호출과 오류 처리는 [flutter_api_kit](https://github.com/cwi112/flutter-api-kit)이 맡고, 함께 설치됩니다.

## 설치

```yaml
dependencies:
  getx_starter_kit:
    git:
      url: https://github.com/cwi112/getx-starter-kit.git
      ref: master
```

## 사용 예

```dart
class HomeView extends BaseView<HomeController> {
  const HomeView({super.key});

  @override
  Widget body(BuildContext context) => PageStateBuilder(
        state: controller.pageState,
        onRetry: controller.loadPosts,
        success: (_) => PostList(controller.posts),
      );
}
```

Repository부터 화면까지 전체 코드는 [사용법](docs/USAGE.md)에, 직접 눌러 보는 예제는 [`example/`](example)에 있습니다.
