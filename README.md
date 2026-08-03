# Sessão Munganga — Releases

Este repositório contém apenas os artefatos de distribuição do app **Sessão Munganga**
(catálogo pessoal de filmes, séries, anime, mangá, livros e jogos). O código-fonte é
privado; este repo público existe só para hospedar o APK, a política de privacidade e a
verificação de integridade do download.

O app é de **uso privado** (não publicado na Play Store, distribuição só por APK direto).

## Como instalar

1. Baixe o APK mais recente na aba [Releases](../../releases).
2. Baixe também `SHA256SUMS.txt` do mesmo release e confira a integridade do arquivo:

   ```
   certutil -hashfile sessao-munganga-vX.Y.Z.apk SHA256
   ```

   (Windows) ou `sha256sum sessao-munganga-vX.Y.Z.apk` (Linux/macOS/Termux) — o hash tem
   que bater com o que está em `SHA256SUMS.txt`.

3. Habilite "Instalar apps desconhecidos" para o navegador/gerenciador de arquivos usado
   pra abrir o APK (Configurações do Android pede isso na primeira instalação).
4. Instale o APK.

O app **não se atualiza sozinho**. A tela Ajustes tem um botão "Verificar atualizações"
que avisa quando sai uma versão nova e abre esta página — o download e a instalação
continuam manuais, o app nunca baixa nem executa nada sozinho.

## Verificando a assinatura

Todo APK publicado aqui é assinado com o mesmo certificado de upload, cuja impressão
digital SHA-256 é:

```
B5:06:96:D9:6F:E2:4E:93:4E:96:64:83:D8:0F:AE:83:51:C7:70:BC:FA:2B:D4:A7:9F:68:31:48:B4:7D:5F:D9
```

Para conferir, com o Android SDK instalado:

```
apksigner verify --print-certs sessao-munganga-vX.Y.Z.apk
```

O campo `Signer #1 certificate SHA-256 digest` tem que bater com o valor acima. Isso
garante que o APK não foi adulterado/reassinado por terceiros — o próprio app também
verifica isso no boot e se recusa a abrir se o certificado não bater.

`applicationId`: `io.github.lucasvss2.tvcatalog`.

## Política de privacidade

[lucasvss2.github.io/tv-catalog-releases/privacidade](https://lucasvss2.github.io/tv-catalog-releases/privacidade)

## Dúvidas

lucas.vss8@gmail.com
