This is the wiki of **Dagor Shader Language Support for Visual Studio Code**, a **VS Code** extension to support **DSHL**.

## About this wiki

The goal of this wiki is to make it easier to understand how this project works. When I explain something, I try to give you some context, but I won't describe the underlying technologies in detail. For this, each page has a _Useful resources_ section, where you can find links that give you more in-depth explanations. In these wiki pages, I'd like to focus on the project structure, ideas behind decisions, tips, and tricks.

## The extension

This is a **VS Code** extension, and its goal is to add full language support for **DSHL** and **HLSL**. If you want to know more about the extension's features, read the [README.md](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio-Code/blob/main/README.md), and the [CHANGELOG.md](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio-Code/blob/main/CHANGELOG.md) files. The extension is published under the **BSD-3** license, which you can read in the [LICENSE](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio-Code/blob/main/LICENSE) file. The extension is published, and it's available both in [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=gaijin.dagor-shader-language-support), and in **VS Code**'s extensions tab.

## Language Server Protocol

The extension uses the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) to provide its features. The Language Server Protocol is basically a specification which standardizes IDE features like code completion, formatting, go to definition, etc. It splits the execution to 2 parts: the client and the server. The client (this repository) is an IDE-specific extension which starts the language server and sends requests towards it as the user interacts with the source code. The [language server](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Server/wiki) (don't confuse it with web servers) answers those requests. This means that although the client is IDE-specific, it's very thin and the language server does the heavy lifting, like analyzing the source code. The Language Server Protocol has many advantages:
* the language server runs in a different process, therefore it won't block the IDE if the analyzation takes a lot of time
* the communication is standardized, so the language server doesn't have to know the IDE's API and doesn't have to be written in the same language
* don't have to write the language features for all the IDEs, you have to write the language server only once, and all client can use it

## Syntax highlight, language configuration

While the [syntax highlight](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Server/wiki/4.0-%7C-Syntax-highlight), and the [declarative language features](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Server/wiki/4.1-%7C-Declarative-language-features) are part of the client, those files are shared between the different clients, therefore stored in the language server's repository.

## TODO

* **Microsoft** is working on **VS Code**'s [WebAssembly](https://webassembly.org/) support, they already wrote a [blog post](https://code.visualstudio.com/blogs/2023/06/05/vscode-wasm-wasi) and then [another one](https://code.visualstudio.com/blogs/2024/06/07/wasm-part2). about it. They also created a [sample extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.wasm-wasi-core). At the moment the support is experimental and not advised for use in production, but _hopefully_, _soon_ there will be _proper_ **WebAssembly** support for **VS Code**, and we'll be able to run the shader compiler in every platform, and even in the browser.
* It'd be a good idea to create an advanced mode or something similar, where you can select one specific interval combination. This way it'd be unambiguous which part of the code is executed and which part is not. With a [Webview](https://code.visualstudio.com/api/extension-guides/webview), and the [Webview UI Toolkit](https://code.visualstudio.com/blogs/2021/10/11/webview-ui-toolkit) it is possible do do it.
* [E2E tests](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio-Code/wiki/4.1-%7C-E2E-tests) only cover **DSHL** macros. It'd be nice to write tests for all the other **DSHL** and **HLSL** language constructs
* Instead of manually releasing the new version, it'd be nice to create a [CD pipeline](https://code.visualstudio.com/api/working-with-extensions/continuous-integration) that does this for us
* Usually upgrading the dependencies are trivial, but **ESLint** requires a new configuration format, but there is a [migrator](https://eslint.org/blog/2024/05/eslint-configuration-migrator/)


## Reporting bugs

If you find a bug, create an issue, but please give me as much information as possible. If it's not obvious, what's the cause of the problem, please include the extension's version, **VS Code**'s version, the operating system, create screenshots or videos, or anything that might be helpful.

## Useful resources

* [HLSL documentation](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl)
* [DirectX Shader Compiler Wiki](https://github.com/microsoft/DirectXShaderCompiler/wiki)
* [DirectX Specs](https://microsoft.github.io/DirectX-Specs/)
* [VS Code documentation: Extension API](https://code.visualstudio.com/api)
* [VS Code documentation: Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)