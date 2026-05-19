# Kiến trúc engine Kyxen

Tài liệu này mô tả hướng kiến trúc đề xuất cho Kyxen ở giai đoạn đầu. Trạng thái hiện tại của project là một engine C++20 tối thiểu, dùng SDL3 để mở cửa sổ, và game `sandbox` link vào target `kyxen::kyxen`.

## Mục tiêu

Kyxen nên phát triển theo hướng **runtime phân tầng với các module dịch vụ rõ ràng**. Trước mắt chưa nên đưa ECS, Vulkan, asset pipeline lớn hoặc renderer phức tạp vào quá sớm. Việc cần ổn định trước là contract nền tảng của engine: vòng đời app, cửa sổ, input, event, thời gian và khung render.

## Cấu trúc thư mục đề xuất

```text
kyxen/
  include/kyxen/
    Core/
    Platform/
    App/
    Input/
    Time/
    Events/
    Assets/
    Renderer/
    Scene/
  src/
    Core/
    Platform/
    App/
    Input/
    Time/
    Events/
    Assets/
    Renderer/
    Scene/

games/
  sandbox/
    src/
      SandboxGame.cpp
      main.cpp
    assets/
```

## Core

`Core` chứa những phần không phụ thuộc SDL, renderer hoặc game:

```text
Core/
  Types.h
  Result.h
  Log.h
  Assert.h
  NonCopyable.h
```

Module này cung cấp kiểu dữ liệu dùng chung, logging, assert và cách biểu diễn lỗi. Game code và các module khác không nên gọi trực tiếp `SDL_Log`; thay vào đó dùng API logging của Kyxen.

## Platform

`Platform` bọc SDL3 lại sau API của engine:

```text
Platform/
  Window.h
  Window.cpp
  PlatformEvents.h
  PlatformEvents.cpp
```

`Window` quản lý `SDL_Window*` bằng RAII. Game và renderer chỉ làm việc với `kyxen::Window`, không phụ thuộc trực tiếp vào SDL nếu không cần.

Ví dụ API mong muốn:

```cpp
kyxen::WindowDesc desc{
    .title = "Sandbox",
    .width = 1280,
    .height = 720,
    .resizable = true,
};

kyxen::Window window(desc);
```

## App Runtime

`App` là nơi điều phối vòng đời engine:

```text
App/
  Application.h
  Application.cpp
  Game.h
  Layer.h
```

Game nên implement một interface đơn giản:

```cpp
class Game
{
public:
    virtual void onInit() {}
    virtual void onUpdate(float dt) {}
    virtual void onRender() {}
    virtual void onEvent(const Event& event) {}
    virtual void onShutdown() {}
};
```

`Application` sở hữu window, clock, input, renderer và event loop. `sandbox` chỉ cần truyền game vào engine:

```cpp
int main()
{
    SandboxGame game;
    return kyxen::run(game);
}
```

Hướng này tốt hơn `kyxen::run()` hard-code toàn bộ logic trong engine, vì game có chỗ rõ ràng để cắm hành vi riêng.

## Events và Input

SDL event nên được chuyển thành event nội bộ của Kyxen:

```text
Events/
  Event.h
  WindowEvent.h
  KeyboardEvent.h
  MouseEvent.h

Input/
  Input.h
  KeyCode.h
  MouseButton.h
```

SDL chỉ tồn tại trong implementation. Game nên viết:

```cpp
if (kyxen::Input::isKeyDown(kyxen::Key::Escape))
{
    // ...
}
```

Game không nên phụ thuộc vào `SDL_SCANCODE_ESCAPE`.

## Time

`Time` quản lý delta time, frame time và timer:

```text
Time/
  Clock.h
  Timestep.h
```

`Application` dùng `Clock` để tính `dt` rồi truyền vào `Game::onUpdate(float dt)`.

## Renderer

Giai đoạn đầu chỉ cần renderer tối thiểu:

```text
Renderer/
  Renderer.h
  Renderer.cpp
  RenderContext.h
  Color.h
```

Ban đầu renderer có thể chỉ clear màu nền bằng SDL renderer hoặc một backend đơn giản. Sau khi contract ổn định mới nâng lên Vulkan, D3D12 hoặc OpenGL.

API mong muốn:

```cpp
renderer.beginFrame();
renderer.clear(kyxen::Color::darkGray());
game.onRender();
renderer.endFrame();
```

## Assets

Chưa cần asset pipeline lớn ngay. Nên bắt đầu bằng path resolver:

```text
Assets/
  AssetPath.h
  AssetManager.h
```

Mục tiêu là để game load asset bằng đường dẫn logic như `"textures/player.png"` thay vì hard-code đường dẫn build output.

## Scene và ECS

Không nên đưa ECS vào quá sớm nếu gameplay chưa rõ. `Scene` nên là phase sau:

```text
Scene/
  Scene.h
  Entity.h
  Components/
    TransformComponent.h
    SpriteComponent.h
```

Nếu dùng ECS, có thể dùng `EnTT`, nhưng nên thêm sau khi `Application`, `Window`, `Input`, `Events`, `Renderer` và `Assets` đã ổn.

## CMake

Target engine vẫn là:

```cmake
add_library(kyxen ...)
add_library(kyxen::kyxen ALIAS kyxen)
```

Game target link vào engine:

```cmake
target_link_libraries(sandbox PRIVATE kyxen::kyxen)
```

Khi source tăng lên, nên liệt kê theo module:

```cmake
add_library(kyxen
  src/App/Application.cpp
  src/Platform/Window.cpp
  src/Input/Input.cpp
  src/Events/Event.cpp
  src/Renderer/Renderer.cpp
)
```

## Roadmap đề xuất

1. Refactor `Application.cpp` hiện tại thành `Window`, `Application` và `Game`.
2. Thêm `Input` và event abstraction.
3. Thêm renderer tối thiểu để clear screen.
4. Cho `sandbox` implement `SandboxGame`.
5. Thêm asset path resolver.
6. Sau đó mới thêm renderer thật, scene và ECS.

## Nguyên tắc thiết kế

- Game không phụ thuộc trực tiếp vào SDL nếu engine đã có abstraction tương ứng.
- Mỗi module có trách nhiệm rõ ràng và public API nhỏ.
- Runtime loop nằm trong engine, hành vi gameplay nằm trong game.
- Build system nên đơn giản, target rõ ràng, không kéo dependency chưa dùng.
- Ưu tiên contract ổn định trước, tối ưu và mở rộng sau.
