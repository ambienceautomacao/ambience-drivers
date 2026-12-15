# ambience-drivers

Loja de drivers oficiais da central Ambience. As centrais só leem este repositório.

## Estrutura

```
index.json          catálogo: a lista de drivers da loja
drivers/<id>.json   um arquivo por driver (o mesmo arquivo que a central baixa em Meus Drivers)
```

O nome do arquivo é o `id` do driver (32 letras/números minúsculos) seguido de `.json`.

## index.json

```json
{
  "drivers": [
    {
      "id": "3fa1c2d4e5f60718293a4b5c6d7e8f90",
      "nome": "LG webOS TV",
      "fabricante": "LG",
      "tipo": "tv",
      "modelos": ["OLED55C1"],
      "versao": "1.0.0"
    }
  ]
}
```

Copie esses campos do próprio arquivo do driver. Opcional: `"descricao": "..."` (aparece na loja).

Entre um driver e outro vai uma vírgula (depois do `}`), e não vai vírgula depois do último.
Se uma entrada tiver erro, só ela some da loja; se o arquivo inteiro tiver erro (ex.: vírgula
sobrando), as centrais mostram o aviso "erro de escrita" até ele ser corrigido.

## Publicar um driver novo

1. Na central, em Meus Drivers, baixe o driver.
2. Coloque o arquivo na pasta `drivers/`.
3. Acrescente o bloco dele no `index.json`.
4. No GitHub Desktop: escreva uma frase, **Commit to main** e depois **Push origin**.

## Atualizar um driver

Troque o arquivo em `drivers/` e aumente a `versao` (ex.: 1.0.0 → 1.0.1) **no arquivo e no
`index.json`**. As centrais que têm o driver passam a mostrar "Atualização disponível".

Depois do Push, as centrais podem levar até uns 5 minutos para ver a mudança.
