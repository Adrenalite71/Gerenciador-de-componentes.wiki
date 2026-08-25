O Gerenciador de Componentes está em constante evolução. Abaixo estão as principais ideias e funcionalidades que pretendemos implementar nas próximas versões do sistema:

### 1. Integração Externa (Webhooks e APIs Locais) 🚀
A criação de um motor via servidor local (`Flask`) executado em *background thread* para permitir que sistemas terceiros (como ERPs ou softwares de **Ordem de Serviço (OS)** em rede local baseados em SQL Server) conversem com o nosso aplicativo. 
*   **Objetivo:** Permitir que técnicos digitem o nome do componente (ex: um IGBT ou um valor de Resistor) no sistema de OS, e o nosso aplicativo intercepte essa string via *POST*, faça uma busca paramétrica (`LIKE`), dê a baixa no estoque e retorne automaticamente o número da Gaveta e Divisão.

### 2. Busca Paramétrica Inteligente
Aprimorar o motor de busca para entender padrões e tolerâncias, especialmente para resistores e capacitores, facilitando a busca direta por valores absolutos.

### 3. Painel de Estatísticas e Relatórios
*   Alertas visuais de estoque mínimo.
*   Gráficos de movimentação de componentes (entradas e saídas).
*   Exportação do inventário atual para planilhas `.csv` e relatórios em PDF.

### 4. Expansão de Categorias Dinâmicas
Adição de novos esquemas para componentes mecânicos e insumos de laboratório (parafusos, fios, solda, malha dessoldadora, etc.), com campos dedicados de comprimento e peso.