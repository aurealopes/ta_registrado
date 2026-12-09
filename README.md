# Tá Registrado

Diário de trabalho para Product Designers: registre o que fez, o que foi alinhado e **por que** cada decisão foi tomada. Depois, consulte o histórico, gere relatórios e transforme demandas concluídas em rascunhos de case de portfólio.

> Protótipo navegável em um único `index.html`, sem build e sem dependências.

## O que dá para fazer

- **Hoje**: registro rápido de fim de expediente, ligado a uma demanda (com ou sem ticket).
- **Registrar**: formulário guiado ou "modo despejo" (texto corrido que a IA separa em registro, decisões e anexos, com revisão antes de salvar).
- **Demandas**: kanban por status e página da demanda com a linha do tempo das decisões (vigente, substituída, revertida).
- **Perguntar por quê**: a IA responde "por que seguimos esse caminho?" a partir das decisões registradas e sinaliza lacunas quando a justificativa não foi anotada.
- **Relatórios**: semanal e mensal, com números calculados e resumo em texto.
- **Cases**: seleção de decisões e anexos para gerar um rascunho de case (página de projeto ou apresentação 16:9).
- **Texto para LinkedIn**: tópicos para a seção Experiência, com opção de citar o cliente pelo nome, pelo segmento ou omitir.
- **Áreas e clientes**: listas editáveis de áreas/times e clientes/projetos, usadas nas demandas.

## Como rodar

Abra o `index.html` no navegador. Se preferir um servidor local:

```bash
npx serve .
# ou
python3 -m http.server
```

## Seus dados

- O projeto se chamava **Trama**. Ao abrir esta versão, os dados salvos com o nome antigo são carregados automaticamente.
- Os registros ficam **somente no `localStorage` do seu navegador**. Nada é enviado para este repositório nem para servidor algum.
- Os dados de exemplo (empresa "Estúdio Norte", cliente "Casa Aurora", pessoas e demandas) são **fictícios**.
- O botão **Restaurar exemplo** volta aos dados fictícios.

## Sobre a IA

O protótipo foi feito como Artifact no claude.ai e usa a capability de IA que o próprio claude.ai injeta na página (`window.claude`). Fora do claude.ai essa capability não existe: o app funciona normalmente, mas as funções de IA (despejo, perguntar por quê, resumo de relatório, case e LinkedIn) ficam desativadas.

Para ter IA fora do claude.ai é preciso um backend próprio (por exemplo, uma função serverless) que chame a API com a chave guardada no servidor. **Nunca coloque chave de API no front-end ou neste repositório.**

## Próximos passos

- Banco de dados com login (ex.: Supabase), mantendo cada pessoa vendo só os próprios dados.
- Upload de imagens e arquivos nos anexos.
- Backend para as chamadas de IA.

Chaves e variáveis de ambiente ficam em `.env`, que está no `.gitignore`.
