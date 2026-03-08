download a ai called olama in ur system then use this code


Stop-Process -Name "ollama*" -Force
$env:OLLAMA_ORIGINS="*"; $env:OLLAMA_HOST="0.0.0.0"

ollama serve
