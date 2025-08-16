# Maquina-Virtual-Lab
Este repositório contém a documentação sobre o lab de Máquinas Virtuais

Projeto: Desvendando os Serviços de Nuvem do Azure

#### Objetivo: Consolidar conhecimentos em máquinas virtuais da Azure.

## Valores de SLA
O SLA (Acordo de Nível de Serviço) da Microsoft Azure é um contrato que define a disponibilidade mínima garantida para cada serviço, além dos créditos oferecidos caso o provedor não cumpra o compromisso.
Entender esses valores é essencial para:
- Dimensionar a confiabilidade de aplicações críticas.
- Calcular riscos em arquiteturas de missão crítica.
- Garantir compensações financeiras em caso de falhas.

### SLA --- Tempo de inatividade por semana --- Tempo de inatividade por mês --- Tempo de inatividade por ano
99%     ---             1,68 h              ---          3,65 dias           ---              7,2 h
99,9%   ---             10,1 min            ---          8,76 horas          ---              43,2 min
99,95%  ---             5 min               ---          4,38 horas          ---              21,6 min
99,99%  ---             1,01 min            ---          52,56 minutos       ---              4,32 min
99,999% ---             6 s                 ---          5,26 minutos        ---              25,9 s

Quanto mais "9" menos tempo indisponível o recurso vai ter, quanto menos "9" mais tempo indisponível o recurso vai ter.

## Criar máquina virtual
As Máquinas Virtuais (VMs) Azure são serviços de computação em nuvem que permitem executar sistemas operacionais e aplicações em ambientes virtualizados, sem a necessidade de hardware físico. Elas podem se criadas por meio do Portal Azure.
Aqui Vimos um pouco sobre a criação de uma máquina virtual pelo portal da Azure:
- Nesse passo aprendemos como criar uma Máquina Virtual.

### Opções de disponibilidade
Em opções de disponibilidade podemos ver que o Azure oferece diversas opções de gerenciamento de disponibilidade e resiliência para os aplicativos.

### Zonas de disponibilidade
Expandem o nível de controle de que você precisa para manter a disponibilidade dos aplicativos e dos dados em suas VMs.

## Contas de armazenamento
- LRS (armazenamento com redundância local)
- GRS (armazenamento com redundância geográfica)
- ZRS (armazenamento com redundância de zona)
- GZRS (armazenamento com redundância de zona geográfica)

Replicando os dados entre data center e região, o que implica diretamente na SLA.

### Custos
É necessário saber o propósito real para a criação desse recurso, pois isto precisa de orçamento bem definido.
