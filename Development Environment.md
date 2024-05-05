# Dev Env

## Microcontrollers

### Required Tools

- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
- [Visual Studio Code](https://code.visualstudio.com/)
  - [stm32-for-vscode extension](https://marketplace.visualstudio.com/items?itemName=bmd.stm32-for-vscode)
- [clang](https://clang.llvm.org/)

#### STM32CubeMX

We use the official code generator from STM to configure che microcontroller and generate the initial code.

#### Visual Studio Code

We use Vscode as an IDE. It's more feature rich and flexible than the official STM IDE.

By default Vscode is pretty bare bones. We use the stm32 extension to make it become a microcontrollers IDE.

After installing the extension follow the [setup instructions](https://github.com/bmd-studio/stm32-for-vscode).

#### clang

We use clang-format for standard and automatic code formatting.

#### Repo template

When starting a new project [create the new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) from the [template](https://github.com/SPaRKLE-UniTN/sw-micro-template)

#### Serial terminal

You can use the terminal you prefer. These are some recommendations:

- GUI
  - [Cutecom](https://gitlab.com/cutecom/cutecom/)
  - [moserial](https://gitlab.gnome.org/GNOME/moserial/)
- Minimal
  - [minicom](https://github.com/Distrotech/minicom)

---

### Known Issues

- If you have problem flashing and/or debugging the micro try to install manually [openocd](https://openocd.org/)