## Dependências
### [Tesseract OCR](https://sourceforge.net/projects/tesseract-ocr.mirror/) ou esse [link](https://tesseract-ocr.github.io/tessdoc/Installation.html)
1. Baixe e instale a versão 5.5.0 ou maior do  Tesseract para Windowns.
2. Na instalação seleciona a linguagem preferida (no exemplo estamos escolhendo Portuguese)
<img width="481" height="140" alt="image" src="https://github.com/user-attachments/assets/2ad74fd2-f934-4719-81c1-d3c38b472a21" />
<img width="457" height="119" alt="image" src="https://github.com/user-attachments/assets/80ec1251-926b-47df-b015-83eb2d8d8207" />


## Instalação e Execução
1. Após baixar e executar pela primeira vez, os seguintes arquivos devem ser criados:
<img width="639" height="74" alt="image" src="https://github.com/user-attachments/assets/c6549964-eeac-4aeb-bdb3-ef14e61dabde" />

2. A aplicação não possui interface visual, a seguinte aba do terminal será aberta (indicando que o software está executando).
<img width="1107" height="133" alt="image" src="https://github.com/user-attachments/assets/52a9cd85-1df2-4933-b240-51bfe2058f39" />

## Configurações
* **tesseract_cmd**: Caminho de instalação do Tesseract;
* **languages**: linguagem utilizada para tradução e leitura (somente português foi testado até o momento);
* **custom_config**: Parâmetros opcionais passados ao Tesseract OCR;
* **voice_id**: Voz utilizada para leitura. Caso não seja encontrada, será carregada a primeira voz configurada no Windows;
* **rate**: Velocidade da leitura;
* **enable_debug**: Caso true, as capturas de telas serão salvas em um diretório do projeto.

É possível adicionar mais vozes ao windows...
[Método para obter vozes naturais.](https://puneet166.medium.com/how-to-added-more-speakers-and-voices-in-pyttsx3-offline-text-to-speech-812c83d14c13)

## Voz
Para encontrar o ID das vozes no windows (PowerShell):
```
Add-Type -AssemblyName System.speech
$synth = New-Object System.Speech.Synthesis.SpeechSynthesizer
$synth.GetInstalledVoices() | foreach { $_.VoiceInfo.Name }
```

No arquivo .ini teremos algo assim: 
**HKEY_LOCAL_MACHINE\\SOFTWARE\\Microsoft\\Speech\\Voices\\Tokens\\${Id}**

## Comandos
* h|H -> para narrar;
* b|B -> para sair da aplicação
* k|K -> para depurar
