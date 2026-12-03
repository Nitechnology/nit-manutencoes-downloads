# NIT Manutenções — downloads

Instaladores do programa **NIT Manutenções** (gestão para assistências técnicas de celular).
O programa abre o sistema online (https://nit-manutencoes.vercel.app) com a sua conta e acrescenta a leitura de
aparelhos pelo cabo USB. Este repositório tem **só os instaladores** — nenhum código.

Baixe em **[Releases](../../releases/latest)**:

| Computador | Arquivo |
|---|---|
| Mac com chip Apple (M1, M2, M3, M4) | `NIT-Manutencoes-<versão>-arm64.dmg` |
| Mac com processador Intel | `NIT-Manutencoes-<versão>-x64.dmg` |
| Windows 10/11 | `NIT-Manutencoes-Setup-<versão>.exe` |

Para saber qual é o seu Mac: menu  › **Sobre este Mac** (“Chip Apple M…” ou “Processador Intel”).

## Instalar no Mac
1. Abra o `.dmg` e arraste **NIT Manutencoes** para a pasta **Aplicativos**.
2. Abra o app pela pasta Aplicativos. Na primeira vez o Mac avisa que não pode verificar o desenvolvedor
   (o app ainda não tem a assinatura paga da Apple). Clique em **Concluído**.
3. Abra **Ajustes do Sistema › Privacidade e Segurança**, role até o aviso do NIT Manutencoes e clique em **Abrir Mesmo Assim**.
   Confirme com a senha do Mac. Das próximas vezes ele abre direto.
4. Entre com o e-mail e a senha que a loja cadastrou para você.

Se o Mac disser que o app “está danificado”, abra o Terminal e rode (uma vez):
```
xattr -cr "/Applications/NIT Manutencoes.app"
```

## Instalar no Windows
Execute o `.exe`. O Windows pode mostrar “editor desconhecido”: clique em **Mais informações › Executar assim mesmo**.

## iPhone no cabo
- Mac: funciona direto (desbloqueie o iPhone e toque em “Confiar”).
- Windows: instale antes o app gratuito **Apple Devices** (Microsoft Store).
