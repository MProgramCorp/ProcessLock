# ProcessLock

ProcessLock é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de estabilizar o frametime em jogos e aplicações pesadas no Windows, reunindo gerenciamento automático de afinidade de núcleos de CPU por perfil, isolamento de processos secundários, limpeza da Standby List de memória, otimização de RAM em tempo real e proteção inteligente de áudio (WASAPI) em uma interface gráfica moderna e responsiva.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o ProcessLock não foi testado!)*
- **Permissões**: Funciona normalmente em modo de usuário padrão; quando uma ação administrativa for necessária (como limpar a Standby List do sistema ou ajustar processos protegidos), o aplicativo oferece a elevação sob demanda via UAC diretamente pela barra lateral.

O ProcessLock é um executável nativo em C++20 / DirectX 11 100% portátil, com runtime estático embutido, sem dependências externas, sem criação de arquivos na pasta do executável e sem instalador.

---

## Funcionalidades

### Hardware & Telemetria em Tempo Real
- **Monitoramento de CPU por Núcleo**: Visualize a carga individual de cada núcleo lógico em tempo real com gráfico histórico (sparkline) de uso médio da CPU.
- **Painel de Memória Física & Standby**: Acompanhe em tempo real a memória ativa, em espera (**Standby Cache**) e livre, com histórico visual de uso.
- **Ações Rápidas de Otimização**: Botões de acesso imediato para **Limpar Standby List**, **Otimizar Abas Inativas** e **Restaurar Afinidades** ao padrão do Windows.

### Monitor de RAM & Atividade
- **Inspeção Inteligente de Processos**: Lista processos em execução com consumo de Working Set, estado de atividade/ociosidade e proteção de áudio, com busca instantânea e filtros rápidos (**Todos**, **Alto Uso**, **Ociosos** e **Protegidos**).
- **Controle Granular de Memória por Processo**: Aplique **Compressão / Baixa Prioridade** (`MEMORY_PRIORITY_LOW`), **Swap / Trim Agressivo** (`EmptyWorkingSet`), **Restaurar Prioridade** ou **Encerrar Processo** com confirmação de segurança.

### Perfis Automáticos (Focus Hook)
- **Ativação Automática ao Focar a Janela**: Detecta automaticamente quando o executável configurado entra em foco, aplicando o perfil instantaneamente e restaurando tudo ao padrão quando você sai do aplicativo/jogo.
- **Seletor Interativo de Núcleos de CPU**: Defina a máscara exata de núcleos permitidos para o processo alvo e ative o **Isolamento de Núcleos** para realocar processos secundários fora dos núcleos reservados.
- **Otimização de Processos Secundários**: Configure listas personalizadas (com presets prontos para navegadores e launchers como Chrome, Edge, Firefox, Brave, Opera, Discord, Steam e Spotify) para reduzir o consumo de RAM em segundo plano.
- **Seletor de Processos em Execução**: Escolha facilmente o executável alvo a partir dos processos abertos no momento, sem precisar digitar nomes manualmente.

### Proteções & Segundo Plano
- **Proteção Automática de Áudio (WASAPI)**: Identifica em tempo real processos com sessões de áudio ativas (música, chamadas, Discord, streams) para evitar que sejam reduzidos ou interrompidos durante a otimização.
- **Bandeja do Sistema (System Tray) com Consumo Zero**: Ao fechar ou minimizar, o ProcessLock permanece leve na bandeja do sistema com loop orientado a eventos (~0% de CPU/GPU quando oculto) e menu rápido para abrir, limpar Standby List ou sair.

---

## Como usar

1. Faça o download do [ProcessLock v1.0.0](https://github.com/MProgramCorp/ProcessLock/releases/tag/v1.0.0) (versão mais recente).
2. Execute diretamente o arquivo `ProcessLock.exe` — não requer instalação.
3. Navegue pelos módulos no menu lateral esquerdo (**Hardware**, **Monitor de RAM**, **Perfis** e **Proteções**) e crie perfis para os jogos ou aplicativos que deseja otimizar.

---

## Sugestões e Relato de Problemas

Feedbacks para o projeto são sempre bem-vindos! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova funcionalidade.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Todos os direitos reservados à **MProgram Corp.**

## Notas de Lançamento

Acompanhe o histórico completo de versões na aba [Releases](https://github.com/MProgramCorp/ProcessLock/releases) do ProcessLock.

---

Agradecemos pelo seu apoio contínuo ao **ProcessLock**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
