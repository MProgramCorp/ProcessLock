# Releases

## [Versão 1.0.0](https://github.com/MProgramCorp/ProcessLock/releases/tag/v1.0.0)
*Versão mais recente do ProcessLock*

### Arquitetura

- **Elevação UAC sob Demanda**: Executa normalmente em modo padrão e oferece elevação administrativa direta pela barra lateral quando uma operação de sistema exigir privilégios de Administrador (como limpeza da Standby List).
- **Bandeja do Sistema com Consumo Zero**: Loop de renderização orientado a eventos que consome ~0% de CPU/GPU quando minimizado ou oculto na bandeja do sistema (*System Tray*).

## Funcionalidades:

- **Hardware & Telemetria em Tempo Real**: Monitoramento ao vivo de uso individual por núcleo lógico de CPU e distribuição de memória física (Ativa, Standby Cache e Livre) com gráficos históricos (*sparklines*), além de ações rápidas para **Limpar Standby List**, **Otimizar Abas Inativas** e **Restaurar Afinidades**.
- **Monitor de RAM & Atividade**: Listagem de processos com consumo de Working Set, status de atividade/ociosidade, busca instantânea e filtros rápidos (**Todos**, **Alto Uso**, **Ociosos** e **Protegidos**), com controles diretos para **Compressão / Baixa Prioridade**, **Swap / Trim Agressivo**, **Restaurar Prioridade** e **Encerrar Processo** com confirmação.
- **Perfis Automáticos (Focus Hook)**: Criação e edição de perfis por executável com seletor de processos em execução, máscara interativa de núcleos de CPU, **Isolamento de Núcleos**, limpeza automática da Standby List ao iniciar o perfil e redução automática de processos secundários (com presets para navegadores e launchers); tudo ativado ao focar a janela alvo e restaurado ao padrão ao sair.
- **Proteções (Áudio WASAPI)**: Detecção automática em tempo real de processos com sessões de áudio ativas (música, chamadas, Discord, streams) para evitar que sejam reduzidos ou interrompidos durante otimizações de memória.

## Verificação de Integridade & Segurança

- **Arquivo:** `ProcessLock.exe`
- **SHA-256:** `3fdecc29a71b5e5dcbbb013afd5c04120d6e434084a448bd323d50aea296bb4e`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/3fdecc29a71b5e5dcbbb013afd5c04120d6e434084a448bd323d50aea296bb4e)

Agradecemos pelo seu apoio contínuo ao ProcessLock. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou feedback, entre em contato conosco. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.
