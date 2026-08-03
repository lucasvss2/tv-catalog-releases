---
title: Política de Privacidade — Sessão Munganga
permalink: /privacidade
---

# Política de Privacidade — Sessão Munganga

Última atualização: 26 de julho de 2026.

## Resumo

O Sessão Munganga **não tem servidor próprio**. Não coletamos, transmitimos nem
armazenamos nenhum dado seu em infraestrutura nossa — porque essa
infraestrutura não existe. Seus dados ficam no seu aparelho, e só saem dele
para os serviços descritos abaixo, sob seu controle.

## Quais dados o App usa e onde ficam

| Dado                                                 | Onde fica                                               | Sai do aparelho?                                        |
| ----------------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------- |
| Sua chave de API do TMDB                             | Keystore do Android (criptografado)                     | Só nas requisições que você faz ao TMDB, com essa chave |
| Histórico de filmes/séries assistidos, notas, listas | Banco local (SQLite cifrado)                            | Não, exceto se você ativar backup na nuvem (ver abaixo)  |
| Snapshot de backup                                   | Sua própria conta Google Drive/OneDrive, se você ativar | Sim, para a nuvem que você escolher e controla           |

Não pedimos cadastro, login com identidade real, nem coletamos nome, e-mail,
telefone ou qualquer identificador pessoal. Não existe conta de usuário no
Sessão Munganga.

## Terceiros que recebem dados

- **TMDB** ([política de privacidade](https://www.themoviedb.org/privacy-policy)) —
  recebe as buscas e consultas que você faz, autenticadas com a sua própria
  chave de API (modelo BYOK). O TMDB só vê o que você pesquisa, não quem você
  é além do que sua conta no TMDB já sabe.
- **Google Drive ou Microsoft OneDrive** — recebem o snapshot de backup **apenas
  se você ativar essa opção**, na sua própria conta. O App usa o escopo
  restrito de dados do próprio aplicativo (`drive.appdata` no caso do Google),
  que não dá acesso a nenhum outro arquivo seu na nuvem. Consulte as políticas
  de privacidade do [Google](https://policies.google.com/privacy) e da
  [Microsoft](https://privacy.microsoft.com/).

Não usamos publicidade, não usamos SDKs de analytics ou rastreamento de
terceiros, e não vendemos nem compartilhamos dados com ninguém além do
estritamente necessário para o app funcionar (acima).

## Identificadores de dispositivo

O App pode gerar um identificador aleatório (UUID), não derivado de hardware,
usado apenas internamente (por exemplo, para nomear o arquivo de backup). Esse
identificador não permite correlacionar seu uso do Sessão Munganga com outros
aplicativos ou serviços.

## Seus direitos (LGPD)

Como não tratamos dados pessoais em servidores próprios — eles ficam no seu
aparelho e, opcionalmente, na sua própria nuvem — o exercício de direitos como
acesso, correção e eliminação é feito diretamente por você:

- **Excluir tudo:** desinstale o App (apaga os dados locais) e, se tiver
  ativado backup, apague o arquivo de backup na sua conta de nuvem — o App tem
  um botão para isso na tela de configurações de backup.
- **Exportar seus dados:** a tela Sobre/Backup oferece exportação dos seus
  dados em formato legível.

Se tiver dúvidas sobre esta política, entre em contato: lucas.vss8@gmail.com.

## Classificação de conteúdo

O App usa a API do TMDB com o filtro `include_adult=false` fixo — conteúdo
adulto é excluído das buscas e listagens em qualquer configuração.

## Mudanças nesta política

Esta política pode ser atualizada em versões futuras do App. A versão vigente
é sempre a publicada junto com a versão instalada e nesta mesma URL. Mudanças
significativas serão sinalizadas na tela Sobre do App.
