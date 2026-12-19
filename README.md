# Charlie

Instaladores oficiais do Charlie para Windows. O Charlie é um assistente que toca música, abre programas, organiza pastas e roda comandos no seu PC, e pergunta antes de fazer o que é arriscado. Saiba mais em **[iamcharlie.cv](https://iamcharlie.cv)**.

Requer Windows 10 ou 11 de 64 bits. Instala só para o seu usuário, sem pedir administrador.

## Instalar

**Baixando:** abra a [versão mais recente](https://github.com/lucxslv/charlie-releases/releases/latest) e, em Assets, baixe `Charlie_X.Y.Z_x64-setup.exe`. Os arquivos `.sig` e `latest.json` são do atualizador do app; não precisa baixar.

**Por comando**, no PowerShell:

```powershell
irm iamcharlie.cv/install | iex
```

Ele baixa a versão mais recente, confere o SHA-256 e só então instala.

## "O Windows protegeu o computador"

O instalador ainda não tem assinatura digital, então o Windows pode mostrar esse aviso. Clique em **Mais informações** e depois em **Executar assim mesmo**. Se quiser ter certeza de que o arquivo é o original, confira antes, na pasta onde baixou:

```powershell
Get-FileHash .\Charlie_*_x64-setup.exe
```

O código tem que ser igual ao SHA-256 mostrado ao lado do arquivo na página da versão.

## Atualizações

Da 1.3.0 em diante, o Charlie avisa quando sai uma versão nova e só instala quando você clica em "Atualizar e reiniciar". Quem tem a 1.2.0 ou anterior precisa instalar a versão nova por cima uma vez.

## Desinstalar

Configurações do Windows → Aplicativos → Aplicativos instalados → Charlie → Desinstalar.

## Direitos

© 2026 Charlie. Todos os direitos reservados. Este repositório distribui apenas os instaladores. O código do Charlie não é público, e nenhum uso além de instalar e usar o app é permitido sem autorização por escrito.
