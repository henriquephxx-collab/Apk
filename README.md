# Central de Atualizações Online — Luana até Henrique

O jogo (a partir da 3.1) lê um manifesto JSON público para saber se há
atualização opcional, atualização obrigatória, bloqueio de versão antiga
ou manutenção. Nenhuma senha/token administrativo fica dentro do APK.

> Estado atual: o servidor **ainda não está hospedado**. Esta pasta traz tudo
> pronto para publicar. Enquanto nenhum endereço for configurado no jogo
> (Configurações → Configurar servidor de atualizações), o jogo abre
> normalmente, inclusive offline, e nenhum save é tocado.

## Opção A — hospedagem estática (mais simples, grátis)

Serve para GitHub Pages, Netlify, Vercel, Cloudflare Pages etc.

1. Suba o arquivo `manifest.json` desta pasta para a hospedagem.
2. Troque `downloadUrl` pelo endereço real (https) do APK mais recente.
3. No jogo, em **Configurações → Configurar servidor de atualizações**,
   cole o endereço público do manifesto, por exemplo:
   `https://seu-usuario.github.io/luana/manifest.json`
4. Para mudar qualquer coisa depois, edite o `manifest.json` na hospedagem
   (o `painel.html` também gera esse arquivo pelo botão
   "Baixar manifest.json", sem precisar de servidor).

## Opção B — servidor Node com painel administrativo

1. Hospede esta pasta em um serviço Node (Render, Railway, VPS etc.).
2. Defina a variável de ambiente `ADMIN_TOKEN` com um segredo forte.
   Esse token é a senha do painel; nunca coloque ele no APK nem no jogo.
3. Comando de início: `node server.js` (usa a porta de `PORT`, padrão 8080).
4. Endereços:
   - `GET /manifest.json` — manifesto público que o jogo lê.
   - `GET /painel` — painel administrativo (pede o token para salvar).
   - `POST /admin/manifest` — publica um novo manifesto (exige
     `Authorization: Bearer SEU_TOKEN`).
   - `GET /admin/history` — histórico de versões publicadas (exige token).
5. No jogo, configure o endereço `https://seu-servidor/manifest.json`.

## Como publicar uma nova versão (exemplo: 3.2)

1. Gere o APK 3.2 com o mesmo pacote `com.luana.jogo` e a mesma chave de
   assinatura das versões 2.5+ (assim instala por cima, sem desinstalar e
   sem perder o progresso).
2. Suba o APK para um endereço https estável.
3. Atualize o manifesto:
   - `latestVersion`: `"3.2"`
   - `downloadUrl`: endereço do APK 3.2
   - `changelog`: o que mudou
   - `mandatoryUpdate`: `false` para atualização opcional, ou `true`
     para obrigatória.

## Como bloquear versões antigas

Defina `minimumVersion` igual à versão nova. Exemplo para desativar a 3.1
quando a 3.2 sair:

```json
{
  "latestVersion": "3.2",
  "minimumVersion": "3.2",
  "mandatoryUpdate": true,
  "maintenance": false,
  "downloadUrl": "https://SEU-ENDERECO/Para_meu_amor_Luana_3.2.apk",
  "changelog": "Nova expansão e melhorias.",
  "message": "Uma nova versão de Luana até Henrique está disponível. Atualize o jogo para continuar sua aventura.",
  "maintenanceMessage": ""
}
```

Quem estiver na 3.1 (e tiver o servidor configurado e internet) verá
"ATUALIZAÇÃO OBRIGATÓRIA!" com os botões **ATUALIZAR AGORA** e
**SAIR DO JOGO**, sem conseguir continuar na versão bloqueada.
Para liberar versões antigas de novo, baixe a `minimumVersion`.

Observação honesta: versões anteriores à 3.1 não têm a Central de
Atualizações, então não recebem bloqueio remoto. O bloqueio vale para a
3.1 em diante. E um bloqueio novo só chega quando o jogo consegue falar
com o servidor; offline, o jogo continua abrindo (a tolerância offline é
configurável no aparelho e, por padrão, não bloqueia ninguém).

## Modo manutenção

Defina `"maintenance": true` e ajuste `maintenanceMessage`. O jogo mostra
"ESTAMOS PREPARANDO UMA NOVA AVENTURA!" com botão de tentar novamente.
Para sair da manutenção, volte para `"maintenance": false`.

## Verificação no jogo

- Ao abrir, ao voltar do segundo plano e em Configurações →
  "Verificar atualizações".
- Consultas automáticas no máximo a cada 6 horas.
- Sem internet, servidor fora do ar ou resposta inválida: o jogo abre
  normalmente e nenhum save é apagado ou corrompido.
