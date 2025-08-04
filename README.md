# EVM LaTeX Highlighting

This repository contains a LaTeX style file (`listings-evm-disasm.sty`) for highlighting EVM (Ethereum Virtual Machine) disassembly code within LaTeX documents.

## Usage

1.  Add `listings-evm-disasm.sty` to your LaTeX project.
2.  In your LaTeX preamble, add the following:

```latex
\usepackage{listings}
\usepackage{xcolor} % Required for colors
\input{listings-evm-disasm.sty}
```

3.  Use the `lstlisting` environment with the `language=EVM` option:

```latex
\begin{lstlisting}[language=EVM]
PUSH1 0x80
PUSH1 0x40
MSTORE
...
\end{lstlisting}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
