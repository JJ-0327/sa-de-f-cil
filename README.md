# sa-de-f-cil
O Saúde+ Fácil é um aplicativo mobile desenvolvido para simplificar o monitoramento diário de saúde, com foco especial na acessibilidade para o público idoso (60+) e no acompanhamento de quatro condições prioritárias do SUS: Hipertensão, Diabetes, Tuberculose e Hanseníase.
# 🩺 Saúde+ Fácil

O **Saúde+ Fácil** é uma proposta de plataforma mobile desenvolvida para simplificar o monitoramento diário de saúde, com foco especial na **acessibilidade para o público idoso (60+)** e no acompanhamento de quatro condições prioritárias do SUS: **Hipertensão, Diabetes, Tuberculose e Hanseníase**.

## 🎯 Objetivo do Projeto
Conectar o cidadão diretamente à sua Unidade Básica de Saúde (UBS) territorial, simplificar a rotina de autocuidado e direcionar casos críticos para a emergência correta, superando as limitações de usabilidade das soluções de e-Saúde tradicionais.

## ✨ Funcionalidades Principais

### 1. Acessibilidade Integrada (Foco 60+)
- **Navegação Rasia:** No máximo 3 toques para acessar qualquer função principal.
- **Alto Contraste:** Botões dimensionados, tipografia ampliada e leitura de tela nativa por comandos de voz.
- **Vínculo com Cuidador:** Emparelhamento com familiar ou profissional de saúde para supervisão de métricas e lembretes de medicação.

### 2. Monitoramento dos Indicadores de Saúde
O sistema cruza métricas registradas com fatores que justificam eventuais descompensações:

| Condição | Métricas | Análise de Fatores |
|---|---|---|
| **Hipertensão** | Aferição sistólica/diastólica e pulso (código de cores: 🟢🟡🔴) | Consumo de sal, esquecimento da medicação, estresse, sedentarismo |
| **Diabetes** | Glicemia (jejum e pós-refeição) e controle de insulina/medicação oral | Ingesta de carboidratos simples, jejum prolongado, variação de peso |
| **Tuberculose** | Rastreio diário de sintomas e progresso da medicação supervisionada | Exposição em recintos fechados, contato com casos confirmados, adesão ao antibiótico |
| **Hanseníase** | Registro gráfico de manchas com alteração de sensibilidade e tratamento mensal (PQT) | Contatos domiciliares próximos e tempo de exposição em regiões endêmicas |

### 3. Geolocalização e Vínculo com a UBS
- Identificação automática da UBS responsável pelo bairro via GPS.
- Exibição de contatos, horários e rotas (a pé ou transporte público).

### 4. Triagem Inteligente de Emergências
- Questionário de sintomas para classificar a gravidade.
- **Sintomas Leves:** Encaminhamento para UBS.
- **Sintomas Graves:** Direcionamento para UPA/Hospital + botão de acionamento imediato do **SAMU (192)**.

## 📊 Matriz Comparativa: e-Saúde Tradicional vs. Saúde+ Fácil

| Requisito | e-Saúde Convencional | Proposta Saúde+ Fácil |
|---|---|---|
| Interface Idoso | Padrão sem adaptações | Tipografia legível, suporte a voz e botões expansivos |
| Leitura de Indicadores | Apenas armazena números | Relaciona resultado com causas e hábitos |
| Alertas de Risco | Avisos genéricos no dispositivo | Notificação síncrona para familiares/cuidadores |
| Rede de Apoio | Lista estática de postos | Roteamento por GPS ponderado pela gravidade |

## 🛠️ Arquitetura Tecnológica Planejada

- **Aplicativo Mobile:** React Native ou Flutter (suporte completo às APIs de acessibilidade do iOS e Android).
- **Back-end:** Node.js ou Python (FastAPI).
- **Banco de Dados:** PostgreSQL ou MySQL (Relacional).
- **Serviço de Mapeamento:** APIs do Google Maps ou OpenStreetMap para rotas em tempo real.
