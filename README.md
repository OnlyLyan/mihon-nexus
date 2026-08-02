# Mihon Nexus

Repositório de extensões pessoal para [Mihon](https://mihon.app).

## Como adicionar

Mihon → Ajustes → Navegar → Repositórios de extensão → adicionar:

```
https://raw.githubusercontent.com/OnlyLyan/mihon-nexus/main/index.pb
```

Requer Mihon 0.20.1 ou mais novo.

## Extensões

| Fonte | Idioma | Versão |
|---|---|---|
| Nexus Mangás | pt-BR | 1.4.1 |

## Assinatura

Os APKs são assinados com um certificado próprio:

```
bd468b22f73bdd3cc172cfd85e42fd33415e72a7de82e33ce7be3de49cc34581
```

O mesmo valor está no campo `signingKey` do índice, então o Mihon reconhece as extensões
deste repositório como confiáveis sem pedir confirmação manual.

## Estrutura

```
index.pb     índice que o Mihon lê (protobuf serializado e comprimido com gzip)
index.json   o mesmo índice em formato legível
index.html   lista simples de links para os APKs
apk/         APKs das extensões
jar/         mesmas extensões no formato que o Suwayomi usa
icon/        ícones referenciados pelo índice
```

O índice é gerado por `publicar-repo.py`, que fica um nível acima desta pasta.
