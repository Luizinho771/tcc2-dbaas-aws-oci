# TCC II: DBaaS MySQL na AWS e na OCI (latência, vazão e custo)

Material de reprodução do Trabalho de Conclusão de Curso "Análise comparativa de serviços DBaaS na AWS e na OCI: latência, vazão e custo do MySQL gerenciado", de Luiz Paulo Pereira de Lima (Bacharelado em Ciência da Computação, UNICAP, 2026), orientado pelo Prof. Pedro Rafael Ximenes do Carmo.

Serviços comparados: Amazon RDS for MySQL 8.4.11 (db.r6i.xlarge, gp3 100 GiB) e OCI HeatWave MySQL 8.4.11 (MySQL.4, 210 GiB), região de São Paulo, novembro de 2026.

## Conteúdo

Os arquivos estão compactados por parte (o upload pela web do GitHub limita o tamanho por arquivo):

| Arquivo | O que tem |
|---|---|
| `kit.zip` | Kit de execução usado nas duas nuvens: instalação do cliente, carga do schema, execução das baterias (HammerDB 6.0, TPROC-C), sondas de latência (`tools/probe.py`), captura de variáveis e agregação. Versão com SHA-256 `4029b2239b738d7cb7b42a23255057d68b950a64dae3ec63b84782d679c0b4ac`. |
| `dados-intensa-aws.zip`, `dados-intensa-oci.zip` | Carga intensa: 100 warehouses, 50 usuários, 5 baterias por serviço (5 min ociosa, 5 de aquecimento, 30 de medição), piloto e smoke. Por bateria: saída do HammerDB, xtprof, sondas (`probes.csv`), status e variáveis antes e depois, vmstat do gerador e `summary.json`. Em `metrics/`, as métricas do CloudWatch e do OCI Monitoring. |
| `dados-leve.zip` | Carga leve: 4 usuários, 3 baterias por serviço, simultâneas nas duas nuvens, e pontos de calibração. |
| `analise.zip` | Scripts de análise: `parse.py` e `deep.py` (agregação e verificações), `leve.py`, figuras (`figs_nt.py`, `figs2_nt.py`, `f7.py`), análise de decisão (`ahp.py`, `sens.py`) e reconstrução do IOPS da OCI (`ociiops2.py`). |

## Notas de uso

- Descompacte os arquivos de dados numa pasta `dados/` ao lado de `analise/`. Os scripts leem de `../dados` ou da variável de ambiente `TCC_DADOS`. `ociiops2.py` roda de dentro de `dados/oci`.
- O kit não contém credenciais: `kit/config.env.example` é um modelo. Nos dados, a senha do usuário de teste e o endpoint do RDS foram substituídos por `<omitido>` e `<rds-endpoint>`.
- Ajustes feitos durante a execução e não incorporados ao kit: encadeamento das baterias (`chain.sh`), desligamento automático do gerador e, na OCI, o critério que ignora "ticks perdidos" das sondas. Estão descritos nos registros de execução do trabalho.
- Métricas de disco do OCI Monitoring: a consulta usou a estatística `sum` sobre um contador acumulado, o que soma de 5 a 6 amostras por minuto. `ociiops2.py` reconstrói o contador dividindo cada minuto pelo número de amostras estimado e calcula a taxa pela diferença no tempo.
- Repetições: as cinco baterias de cada serviço rodaram na mesma instância e na mesma noite. Os intervalos de confiança descrevem essa instância, não a variação entre instâncias do serviço.

## Licença

Código sob licença MIT; dados sob CC BY 4.0. Cite o trabalho ao reutilizar.
