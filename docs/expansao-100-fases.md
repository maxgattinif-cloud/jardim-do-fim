# Jardim do Fim — expansão para 100 fases

## Objetivo de produto
Expandir a campanha de 50 para 100 fases sem remover os cinco mundos, personagens, salvamentos ou progressão já existentes. A expansão deve permanecer solo-first e compatível com HTML5/CrazyGames.

## Regras obrigatórias
- Preservar as fases 1–50 e os IDs existentes de plantas/inimigos.
- Adicionar mundos 6–10, com 10 fases cada e um chefe próprio na fase 60, 70, 80, 90 e 100.
- Não aumentar apenas HP: cada mundo introduz uma mecânica, um inimigo de leitura clara e uma resposta estratégica.
- Todo inimigo com resistência, imunidade, voo, camuflagem ou habilidade especial deve ter ao menos duas respostas viáveis no catálogo de defensores.
- Nenhuma fase pode exigir uma planta única que o jogador ainda não desbloqueou.
- As cartas selecionadas pelo jogador devem ser exatamente as cartas disponíveis na partida; manter cobertura de regressão para esse defeito.
- Progressão, recordes, estrelas, recompensas e salvamento devem aceitar nível 100 e dados antigos devem continuar válidos.
- A dificuldade deve escalar por composição de ondas, terreno, eventos e sinergias; evitar multiplicadores de vida que tornem a partida longa artificialmente.
- Chefes devem ter telegraph visual/temporal antes de ataques que removem ou desativam defensores.

## Mundos novos

| Mundo | Fases | Bioma | Mecânica dominante | Chefe |
|---|---:|---|---|---|
| 6 | 51–60 | Abismo Cristalino | escudos prismáticos, reflexo e fragmentação | Arconte Prismático |
| 7 | 61–70 | Pântano da Praga | contaminação, parasitas e regeneração | Matriarca da Praga |
| 8 | 71–80 | Tempestade Eterna | voadores, mudança de rota e cargas elétricas | Arauto da Tempestade |
| 9 | 81–90 | Reino Congelado | congelamento, armadura de gelo e terreno móvel | Imperador Glacial |
| 10 | 91–100 | O Último Jardim | combinação de mecânicas anteriores e chefe em 4 atos | O Coração do Murchar |

## Novos defensores propostos
Os nomes são provisórios; cada habilidade deve reutilizar ou ampliar uma habilidade real do motor, nunca ser apenas texto.

| Defensor | Função | Contramedida |
|---|---|---|
| Orquídea Prismática | quebra escudos e interrompe reflexão | blindados prismáticos |
| Raiz Sísmica | revela e atordoa unidades subterrâneas | escavadores |
| Lírio Purificador | remove veneno/contaminação de área | portadores da praga |
| Trevo Magnético | desarma armaduras e reduz proteção | unidades metálicas |
| Flor do Véu | revela camuflados e espectrais | ninjas e fantasmas |
| Cacto Tempestade | cobertura antiaérea em cadeia | enxames voadores |
| Cogumelo Antídoto | reduz regeneração e parasitismo | curandeiros/parasitas |
| Árvore Glacial | zona de lentidão e barreira temporária | hordas rápidas |
| Rosa Temporal | desacelera grupos e abre janela de dano | ondas coordenadas |
| Guardiã do Vazio | proteção de emergência em múltiplas linhas | chefes finais |

## Novos inimigos propostos
| Inimigo | Mecânica | Resposta que deve existir |
|---|---|---|
| Zumbi Prismático | reflete projéteis frontais enquanto escudo está ativo | flanqueamento, dano em área ou quebra-escudo |
| Escavador Abissal | reaparece em outra linha após aviso | raiz sísmica, controle de linha |
| Portador da Praga | contamina defensores adjacentes | purificação e foco de fogo |
| Espectro da Tempestade | voo e mudança de linha telegrafada | antiaéreo em cadeia |
| Titã do Gelo Negro | armadura em camadas e pulso de congelamento | fogo, perfuração e janela após pulso |

## Curva de dificuldade
- 1–20: ensinar e reforçar fundamentos.
- 21–40: combinações de classes e inimigos com fraquezas.
- 41–50: domínio dos sistemas atuais e preparação para a expansão.
- 51–60: ensinar escudo/reflexão; chefe exige alternar tipos de dano.
- 61–70: ensinar contaminação; pressão de tempo, sem dano inevitável.
- 71–80: exigir cobertura aérea e resposta a mudanças de rota.
- 81–90: gestão de congelamento, posicionamento e janelas de ataque.
- 91–100: provas de domínio com combinações anunciadas, não aleatórias injustas.

## Critérios de aceite
1. Campanha exibe 10 mundos e 100 fases; fases bloqueadas não podem ser iniciadas.
2. Completar a fase 50 desbloqueia 51; completar 100 conclui a campanha.
3. Salvar e recarregar mantém fase desbloqueada, estrelas, recordes e coleção.
4. Importação de save antigo de 50 fases funciona sem perda.
5. Todos os novos IDs resolvem em sprites, catálogo, motor e filas de inimigos.
6. Cada chefe tem pelo menos 3 transições telegráficas e comportamento de vitória/derrota validado.
7. Testes determinísticos simulam cada fase em diferentes sementes e loadouts; nenhum erro, softlock ou inimigo impossível de derrotar.
8. Build single-file passa e a versão anterior continua disponível até aprovação dos testes.

## Estratégia de entrega
Implementar em branch separada. Primeiro ampliar o modelo de dados e a campanha; depois integrar novos inimigos/defensores ao motor; por fim ajustar progressão/save, testes, balanceamento e build. Não substituir a versão principal nem publicar em produção antes de todos os critérios de aceite.
