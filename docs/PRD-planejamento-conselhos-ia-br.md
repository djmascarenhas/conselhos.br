# PRD E PLANEJAMENTO — APLICATIVO CASA DOS CONSELHOS
## Domínio: conselhos.ia.br

*Documento de requisitos e planejamento preparado em 25/12/2026, a pedido de Djalma Mascarenhas (coordenador eleito pelo CMS), para deliberação da Coordenação e do Plenário da Casa dos Conselhos de Chapada dos Guimarães-MT. Base legal: Lei Municipal nº 1.724/2017. Modelo de referência: CMS/KOS (K com K), com banco de dados e hospedagem em VPS.*

---

## 1. VISÃO

Um aplicativo web único, em **conselhos.ia.br**, que seja a casa digital de todos os Conselhos Municipais de Chapada dos Guimarães: sede compartilhada, secretaria administrativa digital, plenário organizado, documentos e deliberações com transparência sistemática — cumprindo os arts. 2º, 4º e 5º da Lei nº 1.724/2017.

Princípio inegociável: **autonomia de cada Conselho**. A plataforma apoia; quem delibera é cada Conselho, em seu espaço próprio.

## 2. PROBLEMA

- Conselhos funcionam isolados, sem sede digital comum, sem cadastro único, sem arquivo organizado.
- Deliberações não têm divulgação ampla e sistemática, como manda o art. 5º da lei.
- A Secretaria (2 servidores) não tem ferramenta para apoiar 15+ Conselhos.
- Documentos circulam por WhatsApp e se perdem; não há memória institucional pesquisável.

## 3. USUÁRIOS

| Perfil | Quem é | O que faz no app |
|---|---|---|
| Público | Cidadão | Consulta conselhos, atas, deliberações, agenda, documentos públicos |
| Presidente | Presidente de Conselho | Representa o Conselho no Plenário; publica documentos do seu Conselho |
| Conselheiro | Membro de Conselho | Acessa área do seu Conselho; acompanha pautas e atas |
| Coordenação | 3 coordenadores eleitos | Convoca plenárias, aprova agenda, representa a Casa |
| Secretaria | 2 servidores efetivos | Cadastros, atas, arquivo, divulgação, suporte |
| Administrador | Responsável técnico | Usuários, permissões, segurança, backup |

## 4. ESCOPO — MÓDULOS

### 4.1 Portal público (conselhos.ia.br)
- Página inicial da Casa: o que é, lei de criação, coordenação, sede (Rua Santo Antônio, 134, Centro), contato.
- Diretório de Conselhos: cada Conselho com página própria (lei de criação, composição, presidente, agenda, documentos públicos).
- Agenda unificada de reuniões de todos os Conselhos e do Plenário.
- Transparência: atas, deliberações e documentos públicos pesquisáveis.

### 4.2 Plenário
- Cadastro dos presidentes e representantes (art. 5º do Regimento).
- Convocações com pauta e documentos anexos, confirmação de presença.
- Atas da plenária: lavratura, aprovação, publicação.
- Eleições da Coordenação: registro de candidaturas, votação e ata do resultado.
- Agenda anual de trabalhos aprovada.

### 4.3 Espaço de cada Conselho
- Área própria e autônoma por Conselho (CMS, CONDEMA, CMPC, CMDCA, CMAS, CACS-Fundeb e demais).
- Composição (titulares e suplentes), mandato, lei e regimento do Conselho.
- Reuniões: convocação, pauta, presença, ata.
- Documentos: ofícios, resoluções, recomendações, pareceres — com numeração e arquivo.
- Documentos restritos visíveis só ao Conselho de origem (dados sigilosos nunca públicos).

### 4.4 Secretaria digital
- Cadastro único de Conselhos, presidentes e conselheiros.
- Controle de documentos recebidos e expedidos (protocolo).
- Agenda de uso da sede física.
- Painel de pendências: mandatos vencendo, conselhos sem reunião, atas não publicadas.

### 4.5 Comunicação
- Avisos oficiais aos presidentes (e-mail/WhatsApp institucional, sem substituir o grupo).
- Mural de comunicados públicos.
- Integração futura com o KOS para IA de apoio (resumo de atas, busca em documentos), sempre com revisão humana.

## 5. REQUISITOS NÃO FUNCIONAIS

- **Hospedagem**: VPS própria (modelo CMS/KOS), domínio conselhos.ia.br com HTTPS.
- **Banco de dados**: relacional (PostgreSQL), com backup diário automático e cópia externa.
- **Acesso**: login individual, perfis por permissão; nenhum documento restrito acessível sem login.
- **Transparência por padrão**: documento nasce público, salvo marcação expressa de restrição com fundamento legal.
- **Acessibilidade e celular**: uso principal pelo telefone; páginas leves, legíveis, contraste alto.
- **Registro**: toda publicação com autor, data e histórico de alterações (trilha de auditoria).
- **LGPD**: dados pessoais mínimos; sigilo de documentos de origem preservado.

## 6. ARQUITETURA (modelo CMS/KOS)

- Aplicação web única, multi-Conselho: um sistema, espaços separados por Conselho, permissões por perfil.
- Mesmo padrão do CMS/KOS: aplicação + banco de dados na VPS, domínio próprio, publicação controlada.
- Código versionado (GitHub), ambiente de teste antes de produção, publicação só com aprovação da Coordenação.
- O KOS entra como camada de IA e documentos, reaproveitando o que já funciona no CMS, sem misturar os dados de cada Conselho.

## 7. PLANEJAMENTO EM FASES

**Fase 0 — Fundação (deliberação)**
- Aprovação deste PRD e do Regimento Interno pelo Plenário.
- Registro/configuração do domínio conselhos.ia.br e da VPS.
- Cadastro inicial dos Conselhos e presidentes (a partir do grupo da Plenária: 15 membros).

**Fase 1 — Portal e transparência (MVP)**
- Portal público + diretório de Conselhos + agenda unificada.
- Publicação de atas e deliberações do Plenário (começando pela legitimação de 03/12/2026).
- Login da Coordenação e da Secretaria.

**Fase 2 — Plenário e Conselhos**
- Convocações, presença e atas no sistema.
- Espaço autônomo de cada Conselho, começando por CMS, CONDEMA e CMPC (conselhos da Coordenação).
- Protocolo de documentos da Secretaria.

**Fase 3 — Expansão e inteligência**
- Todos os Conselhos na plataforma; painel de pendências da Secretaria.
- Busca unificada em documentos; IA de apoio (KOS) com revisão humana.
- Relatórios anuais de atividades da Casa para o Plenário e a Câmara.

## 8. CRITÉRIOS DE ACEITE

- Cidadão encontra, sem login, qualquer ata ou deliberação pública em até 3 cliques.
- Nenhum documento restrito aparece para quem não é do Conselho de origem (teste obrigatório).
- Secretaria cadastra Conselho, presidente e reunião sem ajuda técnica.
- Backup restaurado em teste antes da entrada em produção.
- Nenhuma publicação em produção sem aprovação da Coordenação.

## 9. RISCOS E CUIDADOS

- **Autonomia**: a plataforma não pode virar instância acima dos Conselhos — regra de desenho e de regimento.
- **Dados sigilosos**: saúde, criança e adolescente e assistência social exigem restrição rigorosa.
- **Continuidade**: senhas, domínio e VPS sob guarda institucional da Casa, não de pessoa física.
- **Adoção**: começar pelos 3 Conselhos da Coordenação; os demais entram com apoio da Secretaria.

## 10. DECISÕES PENDENTES DO PLENÁRIO

1. Aprovar o Regimento Interno e este PRD.
2. Confirmar o domínio conselhos.ia.br e quem o registra em nome da Casa.
3. Definir a VPS (existente do CMS/KOS ou nova) e o custeio (dotação própria da Casa, art. 1º, § 2º, da Lei 1.724/2017).
4. Indicar o administrador técnico e os responsáveis pelo backup.
5. Calendário: data de lançamento do portal (Fase 1).
