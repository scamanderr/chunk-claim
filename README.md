# Chunk Claim

Plugin de proteção de terrenos por chunk (`16x16`) para servidores Minecraft Survival (SMP) rodando em **Calcite**, escrito em **Calx**.

## Recursos (v0.1)

- Reivindicação e liberação de chunks (`/claim`, `/unclaim`).
- Sistema de confiança por jogador (`/trust`, `/untrust`).
- Consulta e listagem de terrenos (`/claim info`, `/claim list`).
- Remoção administrativa (`/claim admin unclaim`).
- Suporte completo às três dimensões (Overworld, Nether e End) sem colisão de coordenadas.
- Proteção contra quebra/colocação de blocos, interação com containers, explosões, pistões na borda, fluxo de fluidos e dano a entidades passivas.
- Persistência em disco com escrita atômica.

## Comandos e Permissões

| Comando                | Descrição                           | Permissão          |
| :--------------------- | :---------------------------------- | :----------------- |
| `/claim`               | Reivindica o chunk atual            | `chunkclaim.use`   |
| `/unclaim`             | Libera o chunk atual                | `chunkclaim.use`   |
| `/trust <jogador>`     | Autoriza um jogador nos seus chunks | `chunkclaim.use`   |
| `/untrust <jogador>`   | Remove autorização de um jogador    | `chunkclaim.use`   |
| `/claim info`          | Mostra informações do chunk atual   | `chunkclaim.use`   |
| `/claim list`          | Lista seus chunks e cota restante   | `chunkclaim.use`   |
| `/claim admin unclaim` | Remove a proteção do chunk atual    | `chunkclaim.admin` |
