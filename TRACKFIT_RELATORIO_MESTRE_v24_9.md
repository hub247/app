# TRACKFIT — RELATÓRIO MESTRE v24.8.2

## Fonte de verdade
Evolução incremental sobre a arquitetura consolidada. Persistência oficial `gymwp.v1`. Não reconstruir o app.

## Ajustes v24.8.2
1. Carga `− / DEFINIR ou valor / +` corrigida na Tela 3 sem depender do antigo `#cW`.
2. `INICIAR SÉRIE` em exercício por tempo conectado ao cronômetro progressivo já existente (`startTimedPrep`/`startTimedRun`).
3. Tela 3 recebe Finalizar treino e Descartar treino além de Pausar/Retomar.
4. Finalização incompleta pede confirmação e mantém somente o realizado. Descarte pede confirmação explícita.
5. Cards Compartilhar relatório / Compartilhar para análise alinhados e responsivos.
6. Mobile: fontes auxiliares, navegação inferior, botões e áreas de toque ampliados.
7. Identidade unificada: Thiago verde; Natália rosa. Logo, CTAs, progresso, estados ativos, barra de sessão e seletor suspenso acompanham o perfil. Laranja continua descanso e vermelho perigo.
8. Tempo exibido de descanso considera o descanso ativo; execução é total menos descanso.
9. Cardio valida geolocalização antes de criar sessão e permite descartar atividade com confirmação.
10. Tutorial atualizado para Thiago verde / Natália rosa.

## Preservado
Tela normal/Modo Foco compartilham sessão; descanso dual; barra global Treino em andamento; 14 anatomias; cargas; históricos; nutrição; evolução; cardio; `gymwp.v1`.


## v24.8.3 — SAFE AREA PWA iOS E TEMA POR PERFIL
- `viewport-fit=cover` habilitado.
- PWA/standalone aplica `safe-area-inset-top`, mantendo TrackFit, perfil e barra de treino abaixo de relógio/sinal/bateria.
- Safari normal não recebe padding superior artificial.
- Navegação inferior aplica `safe-area-inset-bottom` para respeitar o indicador de gesto do iPhone.
- Fallback `navigator.standalone` incluído para iOS.
- Perfil Natália: seleções/tabs/chips/progresso residuais passam a rosa de identidade.
- Perfil Thiago permanece verde. Azul fica reservado a funções neutras/secundárias.
- profile-thiago.jpg foi preservado como fonte adicional; o caminho oficial usado pelo app continua `assets/profile-thiago.png`.
- Preservados `gymwp.v1`, carga, exercício por tempo, finalizar/descartar treino, descanso dual, barra global e demais ajustes da v24.8.2.


## v24.9 — FLUXO DE TREINO AVANÇADO
- Última série finaliza normalmente e abre confirmação para encerrar ou continuar a sessão.
- Navegação livre entre todos os exercícios preserva séries e sessão.
- Pular exercício permite próximo, após exercício escolhido, final ou pular no dia.
- Exercícios por tempo usam contagem progressiva livre; concluir salva o tempo e inicia descanso.
- Após o descanso, séries seguintes por tempo entram automaticamente em 10 s de preparação; o usuário pode cancelar e retomar manualmente.
- Progressão por tempo: múltiplas séries usam média consolidada; uma série usa o maior tempo realizado como referência mínima.
- Repetições e carga podem usar o mecanismo de replicação Só esta série / Replicar para as próximas.
- Edição de séries, meta/repetições/tempo e carga disponível durante a sessão, com confirmação de persistência.
- Após última série por tempo, popup informa o próximo exercício enquanto o descanso continua.
- Anatomias são ampliáveis por toque na ficha e no treino.
- Progressão de carga oferece aumentar/reduzir de 1 a 10 kg, outro valor e manter carga.
- Safe Area iOS/PWA, identidade Thiago verde/Natália rosa, descanso dual, barra global e gymwp.v1 preservados.
