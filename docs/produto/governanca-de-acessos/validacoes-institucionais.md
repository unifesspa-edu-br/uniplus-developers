---
title: Validações institucionais pendentes
description: Checklist das validações institucionais exigidas antes da produção para os atos de governança de acessos e o Termo de Confidencialidade e Responsabilidade, com campos para registrar cada resultado.
fonte_canonica: "ADR-0162 do uniplus-api; resultados registrados a partir dos atos da Unifesspa"
estado_publicacao: "versão 1 do termo aprovada; demais validações pendentes"
---

# Validações institucionais pendentes

As demais minutas desta seção não presumem aprovação. A versão 1 do Termo de Confidencialidade e Responsabilidade foi aprovada pela Portaria nº 1915/2026, Anexo I. A implementação e a HML seguem sem os atos pendentes, mas a entrada em produção depende deles ([ADR-0162](https://github.com/unifesspa-edu-br/uniplus-api/blob/main/docs/adrs/0162-separacao-das-atribuicoes-de-governanca.md)). Preencha cada campo com o número e a data do ato ou do documento que registra o resultado; enquanto o campo estiver em aberto, a validação está pendente.

## Checklist

- [ ] **Indicação do Representante do controlador pela Reitoria**, titular e substituto.
- [ ] **Aprovação institucional das demais minutas** da [portaria normativa](./portaria-e-designacao.md), da [designação](./portaria-e-designacao.md#minuta-de-designação-do-representante-do-controlador) e dos [termos](./termos.md), com orientação dos Encarregados de dados, e de eventuais versões posteriores do Termo de Confidencialidade e Responsabilidade.
- [ ] **Validação do nível de assinatura pela Procuradoria**, para os atos e para o aceite eletrônico do Termo de Confidencialidade e Responsabilidade.
- [x] **Versão 1 do Termo de Confidencialidade e Responsabilidade e ato de aprovação** definidos pela Portaria nº 1915/2026, Anexo I.

## Indicação pela Reitoria

| Campo | Registro |
|---|---|
| Documento de indicação | [Nº E DATA DO DOCUMENTO], em aberto |
| Titular indicado | [NOME], [SIAPE] |
| Substituto indicado | [NOME], [SIAPE] |
| Gestor de acessos, Representante do Controlador e Encarregado de dados são pessoas distintas? | [CONFIRMAR], obrigatório: funções incompatíveis (Portaria nº 1915/2026, art. 8º, § 2º; UNI-REQ-0370) |

## Aprovação do texto

| Campo | Registro |
|---|---|
| Orientação dos Encarregados de dados | [Nº E DATA DO DOCUMENTO], em aberto |
| Ato de aprovação da portaria normativa | [Nº DA PORTARIA], em aberto |
| Ato de designação do Representante | [Nº DA PORTARIA], em aberto |
| Ato de aprovação da versão 1 do Termo de Confidencialidade e Responsabilidade | Portaria nº 1915/2026, Anexo I |
| Versão do termo aprovada | Versão 1, texto do Anexo I da Portaria nº 1915/2026 |
| Eventuais versões posteriores e respectivos atos de aprovação | [VERSÃO E ATO], em aberto quando houver |

## Validação do nível de assinatura

| Campo | Registro |
|---|---|
| Manifestação da Procuradoria | [Nº E DATA DO PARECER], em aberto |
| Nível exigido para os atos e termos dos designados | [SIMPLES \| AVANÇADA \| QUALIFICADA], em aberto |
| Nível exigido para o aceite do Termo de Confidencialidade e Responsabilidade | [SIMPLES \| AVANÇADA \| QUALIFICADA], em aberto |
| Necessidade de desenho de assinatura avançada no Uni+ | [NÃO \| SIM, COM ISSUE Nº], em aberto |

O desenho atual do aceite corresponde à assinatura eletrônica simples. Se a Procuradoria exigir assinatura avançada ou qualificada para o aceite, abre-se issue própria para o desenho antes da produção, e o número dela é registrado acima.

## Versão para produção

| Campo | Registro |
|---|---|
| Ato que aprova a versão para produção destes documentos | [ATO DE APROVAÇÃO], em aberto |
