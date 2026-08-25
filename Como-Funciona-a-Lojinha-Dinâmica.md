# 🛒 A Lojinha Dinâmica de Packs

Um dos maiores problemas de softwares de inventário é que eles ou vêm vazios (obrigando o usuário a cadastrar milhares de peças na mão) ou vêm com um banco de dados gigantesco e pesado com componentes que o usuário nunca vai usar.

Para resolver isso, criamos a **Lojinha Dinâmica de Packs**.

## A Arquitetura (Manutenção Zero)
O aplicativo possui um cliente HTTP nativo que consome diretamente a **API REST pública do GitHub**. 

Sempre que o usuário abre a janela de gerenciamento de pacotes, o sistema faz uma requisição `GET` para a seguinte rota:
`https://api.github.com/repos/Adrenalite71/Gerenciador-de-Componentes/contents/packs`

### O Fluxo:
1. **Leitura:** A API do GitHub devolve um mapeamento de todos os arquivos `.json` presentes na pasta `/packs` do repositório.
2. **Exibição:** O aplicativo lê os nomes dos arquivos e monta a vitrine de download em tempo real.
3. **Injeção:** Quando o usuário clica em "Baixar", o app faz o download do arquivo *Raw* (texto puro), valida a estrutura estruturada e faz o *parse* automático inserindo os novos componentes diretamente no banco SQLite local.

Isso significa que **não precisamos lançar atualizações do software (novos `.exe`)** para adicionar novos componentes. Qualquer pessoa da comunidade pode criar um Pack (ex: "Kit Arduino", "Inversores de Potência"), enviar para o repositório, e ele aparecerá instantaneamente para todos os usuários do mundo!