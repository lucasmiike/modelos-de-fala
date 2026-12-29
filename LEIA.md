# Modelos de fala em 8 bits

Dois modelos que transformam fala em texto. São os modelos Whisper, da OpenAI, gravados em outro formato: o do CTranslate2, com os números em 8 bits (int8). Foram testados no processador do computador, com o ctranslate2 4.8.4.

Os 10 arquivos ficam em **Releases**, na etiqueta `int8-v1`. Aqui ficam só este texto, as licenças e as somas.

Este repositório não é da OpenAI e não tem ligação com ela.

## De onde vieram

| Pasta daqui | Modelo original (Hugging Face) | Revisão do original | Licença |
| --- | --- | --- | --- |
| `whisper-large-v3-turbo-int8` | [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | `41f01f3fe87f28c78e2fbf8b568835947dd65ed9` | MIT |
| `whisper-small-int8` | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | `973afd24965f72e36ca33b3055d56a652f456b4d` | Apache 2.0 |

Os dois modelos originais são da OpenAI.

## O que foi mudado

Cada modelo original passou pelo conversor do CTranslate2 (`ctranslate2.converters.TransformersConverter`), com `quantization="int8"`. Mudou o formato do arquivo, e os números passaram a ser gravados em 8 bits. Ninguém treinou o modelo de novo.

Em cada pasta:

- `model.bin`, `config.json` e `vocabulary.json` saíram do conversor. São arquivos mudados em relação ao original.
- `tokenizer.json` e `preprocessor_config.json` são cópias do original, sem mudança. A soma de cada um é igual à do arquivo do Hugging Face, na revisão da tabela.

## Como baixar

Cada modelo é uma pasta com 5 arquivos. Em Releases, o nome de cada arquivo é `PASTA--NOME`. Por exemplo, `whisper-small-int8--model.bin` é o `model.bin` da pasta `whisper-small-int8`.

O endereço de cada arquivo termina em `/releases/download/int8-v1/PASTA--NOME`. Depois de baixar, confira as somas com `shasum -a 256 -c SHA256SUMS`.

## Licença

Cada modelo continua com a licença do original. Os textos estão na pasta `LICENCAS` e também em Releases, ao lado dos arquivos.

- `ouvido-modelo-grande-MIT.txt`: vale para o `whisper-large-v3-turbo-int8`. É a licença MIT do Whisper, com o aviso "Copyright (c) 2022 OpenAI".
- `ouvido-modelo-pequeno-Apache-2.0.txt`: vale para o `whisper-small-int8`. É a licença Apache 2.0.

Quem passar estes arquivos adiante precisa levar junto o texto da licença. No modelo com Apache 2.0, também o aviso de que os arquivos foram mudados.

## Somas (sha256)

| Arquivo | Bytes | sha256 |
| --- | ---: | --- |
| `whisper-large-v3-turbo-int8--config.json` | 2.263 | `b0253ea6c0d3bea6b1e19e91a02acfd3b53f4467362efcb5a3e6b16c9b3a9b7e` |
| `whisper-large-v3-turbo-int8--model.bin` | 814.054.531 | `7482f978f9493b93b3d0bf68a148a1a62ca02547e8ee981358ff8ef2de8a9418` |
| `whisper-large-v3-turbo-int8--preprocessor_config.json` | 340 | `7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711` |
| `whisper-large-v3-turbo-int8--tokenizer.json` | 2.710.337 | `297b13372ac43916285644fb9687add3cc62ee2a1adb60da3dc25cc94c1871fd` |
| `whisper-large-v3-turbo-int8--vocabulary.json` | 1.068.114 | `c69260f2ab26d659b7c398f9a2b2b48ed0df16c3b47d7326782fd9cba71690c1` |
| `whisper-small-int8--config.json` | 2.370 | `b55496ac7940a7ae47d2c01eab40edfd8701feec1229d9cce3b40014383fb828` |
| `whisper-small-int8--model.bin` | 248.203.797 | `ca732cb1379efc49417d028465f543d83a39de2c61f3027678de103dc404ce73` |
| `whisper-small-int8--preprocessor_config.json` | 184.990 | `9b5cd03a36fbb8a627c64d98a5b5b126ead95a77720723944487311f0110b666` |
| `whisper-small-int8--tokenizer.json` | 2.480.466 | `27fc476bfe7f17299480be2273fc0608e4d5a99aba2ab5dec5374b4482d1a566` |
| `whisper-small-int8--vocabulary.json` | 1.068.103 | `5ad28279db5e546349708b9a74736e2c018737ac5a600f1048f1f26c99b85b47` |

Ao todo, 10 arquivos e 1.069.775.311 bytes.
