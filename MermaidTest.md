```mermaid
graph TD
  source["Markdown"] --> md2pdf["md2pdf"]
  md2pdf --> pandoc["pandoc"]
  pandoc --> html["HTML"]
  html --> weasy["WeasyPrint 67.0"]
  weasy --> pdf["PDF"]
  md2pdf -. "for the blocks that need an image" .-> renderers["graphviz · mermaid-cli · PlantUML · MathJax"]
  renderers -. "images" .-> html
  classDef plain fill:#eef3f8,stroke:#10263f,stroke-width:1px,color:#10263f
  classDef end fill:#10263f,stroke:#10263f,color:#ffffff
  classDef dashed fill:#eef3f8,stroke:#10263f,stroke-width:1px,stroke-dasharray:4 3,color:#10263f
  class source,pdf end
  class renderers dashed
  class md2pdf,pandoc,html,weasy plain
```
