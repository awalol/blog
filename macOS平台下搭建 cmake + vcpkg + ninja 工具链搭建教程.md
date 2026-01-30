# macOS平台下搭建 cmake + vcpkg + ninja 工具链搭建教程

先说结论：使用CLion搭建最简单快捷，而且有UI管理vcpkg安装的依赖

## Part1: 安装必要工具
### 安装 Homebrew
[homebrew](https://brew.sh/) 是 macOS 平台上非常流行的包管理器，类似于Debian系的apt，Arch系的pacman？总之它极大简便了我们安装开发工具的过程
安装homebrew也非常简单，只需要把下面这条命令复制到终端执行即可。（该命令来源于 homebrew 官网，如有更新则以官网的命令为准）
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 使用 brew 安装必要工具
我们需要的 cmake ninja 这两个都可以通过brew快速安装
在终端执行下面命令即可
```bash
brew install cmake ninja
```

### 安装 vcpkg
建议vcpkg手动安装，因为在后面需要用到vcpkg的绝对路径

首先先切换到你中意的目录，我就直接选择在用户目录下（/Users/awalol）
#### 第一步：克隆vcpkg的仓库
```bash
git clone https://github.com/microsoft/vcpkg.git
```
#### 第二步：运行安装脚本
切换到vcpkg的目录
```
cd vcpkg
```
执行安装脚本
```bash
./bootstrap-vcpkg.sh
```

#### 第三步：添加环境变量
我使用的是zsh，因此这里以zshrc为例，使用的bash的自行探索

打开zshrc
```bash
nano ~/.zshrc
```
在文件开头添加:
```bash
export PATH="$HOME/vcpkg:$PATH"
```
建议在末尾再添加一个：
```bash
export VCPKG_ROOT="/Users/awalol/vcpkg" # 示例，改成你的vcpkg安装目录
```

#### 第四步：添加CMake集成
在终端执行以下命令
```bash
vcpkg integrate install
```
执行以后会有这个输出，记好这个路径
> Applied user-wide integration for this vcpkg root.
CMake projects should use: “-DCMAKE_TOOLCHAIN_FILE=/Users/awalol/vcpkg/scripts/buildsystems/vcpkg.cmake"

### 配置项目
新建个项目文件夹，并切换过去

#### 新建vcpkg项目
```bash
vcpkg new --application
```
添加个fmt为后面测试编译是否正常
```
vcpkg add port fmt
```

#### 配置CMake
第一步：新建CMakeLists.txt
<details>
  <summary>点击查看内容</summary>

```cmake
cmake_minimum_required(VERSION 4.2)
project(HelloWorld) # 项目名称

set(CMAKE_CXX_STANDARD 20) # C++标准库版本

add_executable(HelloWorld main.cpp) # 添加源码文件

# 绑定VCPKG安装的依赖
find_package(fmt CONFIG REQUIRED)
target_link_libraries(HelloWorld PRIVATE fmt::fmt)
```
</details>
第二步：新建CMakePresets.json
<details>
  <summary>点击查看内容</summary>

```json
{
    "version": 8,
    "configurePresets": [
        {
            "name": "Debug",
            "generator": "Ninja",
            "displayName": "Clang-Debug",
            "binaryDir": "${sourceDir}/cmake-build-debug",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug",
                "CMAKE_C_COMPILER": "/usr/bin/clang",
                "CMAKE_CXX_COMPILER": "/usr/bin/clang++",
                "CMAKE_MAKE_PROGRAM": "/opt/homebrew/bin/ninja",
                "CMAKE_TOOLCHAIN_FILE": "/Users/awalol/vcpkg/scripts/buildsystems/vcpkg.cmake"
            }
        },
        {
            "name": "Release",
            "generator": "Ninja",
            "displayName": "Clang-Release",
            "binaryDir": "${sourceDir}/cmake-build-release",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release",
                "CMAKE_C_COMPILER": "/usr/bin/clang",
                "CMAKE_CXX_COMPILER": "/usr/bin/clang++",
                "CMAKE_MAKE_PROGRAM": "/opt/homebrew/bin/ninja",
                "CMAKE_TOOLCHAIN_FILE": "/Users/awalol/vcpkg/scripts/buildsystems/vcpkg.cmake"
            }
        }
    ]
}
```
</details>

第三步：添加测试文件 main.cpp
```cpp
#include <fmt/core.h>

int main(){
    fmt::print("HelloWorld");
    return 0;
}
```

第四步：配置编译目录并编译
```bash
# 生成构建目录
cmake -B <构建目录> --preset <构建预设>
如：
cmake -B build --preset Debug

# 编译
cmake --build <构建目录>
```

到这里已经完成了这一套工具链的构建系统的搭建，切换到你的构建目录，你会看到一个 HelloWorld 的二进制文件