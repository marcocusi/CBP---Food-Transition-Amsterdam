# CBP Food Transition Amsterdam
## Index
### Google Drive
https://drive.google.com/drive/folders/1l5EV0FMl83YtRiysL-CitpJMCcYxNbSV?usp=share_link
### MyBIB References
https://www.mybib.com/#/?sharingCode=MoldyOverwroughtGnu86
COLOR CODES: 
Purple: land use
Red: Society
### Overleaf LaTex
https://www.overleaf.com/project/6ac8a85e9907ab74054e891a/share#3d987a4512cc7b9f2d43a020b4af8710370e3310b602789f
### Project Management
https://www.monday.com
### Notebook: cld_extraction.ipynb
Extracts signed causal links from articles in input/ and writes output/cld_output.xlsx (sheets Elements and Connections) for import into Kumu. A local language model (qwen2.5:7b-instruct) is used to extracts candidate links, each checked against the source text. Results are aggregated to one connection per variable pair. An optional verification model (gemma3:12b) checks signs. The model is limited, so double check is sugested.
