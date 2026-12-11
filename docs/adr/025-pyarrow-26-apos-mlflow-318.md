# ADR-025: pyarrow 26 após o destrave do MLflow 3.18

## Estado

Aceita.

## Contexto

A ADR-007 limitou o pyarrow à série 25.x por restrição do MLflow 3.17. O pull request consolidado #27, de novembro de 2026, elevou o MLflow para 3.18.0 junto com o restante da stack de dados. Com o destrave, o Dependabot reapresentou a atualização major do pyarrow (26.0.1), antes fechada sem merge na época da restrição. Pelas diretrizes do repositório, aumento major de dependência de runtime exige ADR, smoke completo e revisão.

## Decisão

O pyarrow passa a 26.0.1, fixado por versão exata como as demais dependências. O item da ADR-007 que limitava o pyarrow à série 25.x fica superado por esta ADR; o restante da ADR-007 continua valendo, incluindo os demais limites de compatibilidade registrados nela e a política de versão exata.

O ganho mensurável é manter o formato Arrow em série suportada e compatível com o MLflow 3.18 já em uso, em vez de acumular defasagem sobre um limite cuja causa desapareceu. A resolução completa do ambiente foi conferida na consolidação de dezembro de 2026: `pip check` sem requisitos quebrados, ciclo completo e smoke verdes com o conjunto novo.

## Consequências

- Ambientes com venv anterior reinstalam o conjunto a partir do `pyproject.toml` atualizado, como em qualquer troca de pin.
- Nenhuma migração de dados foi necessária: o ciclo completo e o smoke rodaram sobre os dados sintéticos sem ajuste de formato.
- Atualizações futuras do pyarrow dentro da série 26 seguem o fluxo normal de dependências; um novo major volta a exigir ADR.

## Alternativas consideradas

- Manter o pyarrow na série 25.x: preservaria a letra da ADR-007, mas manteria um limite cuja justificativa (MLflow 3.17) não existe mais.
- Fixar faixa aberta para o pyarrow: facilitaria atualizações futuras, mas contraria a política de versão exata da ADR-007, que é o que garante reprodutibilidade entre o caminho venv e o caminho Docker.
