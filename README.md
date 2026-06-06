# 📊 Bolsa Família — Painel Gerencial com Row Level Security

Projeto desenvolvido para a disciplina **Business Intelligence II** do curso de graduação do **CEUB**, sob orientação do Prof. Msc. Pedro H. Mello Pereira.

O painel tem como objetivo permitir o acompanhamento dos repasses mensais do Programa Bolsa Família, com controle de acesso por perfil de usuário implementado via **Row Level Security (RLS)** no Power BI.

---

## 🗂️ Estrutura do Modelo Semântico

### Tabelas

| Tabela | Tipo | Descrição |
|---|---|---|
| `fato_bolsa_familia` | Fato | Dados dos repasses mensais do programa |
| `dim_regioes` | Dimensão | Mapeamento de UF para região geográfica |
| `dim_usuarios_rls` | Dimensão | Mapeamento de e-mail de usuário para região permitida |

---

### `fato_bolsa_familia`

| Coluna | Tipo | Descrição |
|---|---|---|
| MES | Inteiro | Mês de competência extraído da coluna original |
| ANO | Inteiro | Ano de competência extraído da coluna original |
| UF | Texto | Sigla do estado |
| CÓDIGO MUNICÍPIO SIAFI | Texto | Código do município no sistema SIAFI |
| NOME MUNICÍPIO | Texto | Nome do município beneficiado |
| CPF FAVORECIDO | Texto | CPF parcialmente mascarado do beneficiário |
| NIS FAVORECIDO | Texto | Número de Identificação Social |
| NOME FAVORECIDO | Texto | Nome completo do beneficiário |
| VALOR PARCELA | Decimal | Valor do repasse em reais |

---

### `dim_regioes`

| Coluna | Tipo | Descrição |
|---|---|---|
| Regiao | Texto | Nome da região geográfica |
| UF | Texto | Sigla do estado (chave de relacionamento) |

---

### `dim_usuarios_rls`

| Coluna | Tipo | Descrição |
|---|---|---|
| email_usuario | Texto | E-mail do gestor regional |
| regiao_permitida | Texto | Região que o usuário tem permissão de visualizar |

---

## 🔗 Relacionamentos

| De | Para | Cardinalidade | Direção de Filtro |
|---|---|---|---|
| `fato_bolsa_familia[UF]` | `dim_regioes[UF]` | Muitos para um | Única |
| `dim_regioes[Regiao]` | `dim_usuarios_rls[regiao_permitida]` | Muitos para um | Única |

---

## 📐 Medidas DAX

```dax
