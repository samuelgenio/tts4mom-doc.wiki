## tts4mom 2 — instalação

A partir da versão 2, **não é mais preciso** instalar o Tesseract, configurar arquivos `.ini`
nem procurar IDs de voz no registro do Windows. Basta baixar e rodar o instalador.

1. Baixe o `tts4mom-<versão>-setup.exe` em
   [Releases](https://github.com/samuelgenio/tts4mom/releases).
2. Execute o instalador (não precisa de administrador). No aviso do SmartScreen, clique em
   **Mais informações → Executar assim mesmo**.
3. Abra o jogo e aperte **F8** quando aparecer um texto, ou **F11** para a leitura automática.

**Guia completo, com configurações e solução de problemas:**
[docs/INSTALACAO.md](https://github.com/samuelgenio/tts4mom-doc/blob/main/docs/INSTALACAO.md)

| Tecla | Ação |
|---|---|
| F8 | Ler agora |
| F9 | Parar |
| F10 | Repetir |
| F11 | Leitura automática |
| F7 | Pausar |

---

<details>
<summary>Versão 1 (MVP de julho de 2025): instruções antigas</summary>

A versão 1 exigia o Tesseract OCR 5.5+ instalado com o idioma português, um `config.ini`
com `tesseract_cmd`, `voice_id` e `rate`, e usava as teclas `H` (narrar), `B` (sair) e `K`
(depurar). Ela continua disponível na pasta `v1/` do
[repositório do código](https://github.com/samuelgenio/tts4mom), mas não é mais mantida.
</details>
