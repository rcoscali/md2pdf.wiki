# Mermaid probe

```mermaid
%%{init: {"theme":"base","themeVariables":{"edgeLabelBackground":"#ffffff","fontSize":"13px","lineColor":"#10263f"}}}%%
graph TD
  source["Markdown"] --> md2pdf["md2pdf"]
  md2pdf --> pandoc["pandoc"]
  pandoc --> html["HTML"]
  html --> weasy["WeasyPrint 67.0"]
  weasy --> pdf["PDF"]
  md2pdf -.->|"blocks needing an image"| renderers["graphviz · mermaid-cli<br/>PlantUML · MathJax"]
  renderers -.->|"images"| html
  classDef plain fill:#eef3f8,stroke:#10263f,stroke-width:1px,color:#10263f
  classDef dark fill:#10263f,stroke:#10263f,color:#ffffff
  classDef dashed fill:#eef3f8,stroke:#10263f,stroke-width:1px,stroke-dasharray:4 3,color:#10263f
  class source,pdf dark
  class renderers dashed
  class md2pdf,pandoc,html,weasy plain
```
