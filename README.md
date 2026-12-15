# Resume

My resume, written in LaTeX.

Two versions, each tailored to a kind of role:

| Role | PDF |
| --- | --- |
| AI Engineer | **[Qussai-AI-Resume.pdf](Qussai-AI-Resume.pdf)** |
| Software Engineer | **[Qussai-SWE-Resume.pdf](Qussai-SWE-Resume.pdf)** |

Each PDF is built from the `.tex` file with the same name. The layout, header, education, awards and experience entries they share live in `preamble.tex`, so a change there updates both.

## Build

Requires a LaTeX distribution (e.g. TeX Live or MiKTeX).

```sh
pdflatex Qussai-AI-Resume.tex
pdflatex Qussai-SWE-Resume.tex
```

## Credits

Based on [sb2nov/resume](https://github.com/sb2nov/resume).

## License

[MIT](LICENSE)
