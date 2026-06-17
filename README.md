# 🖥️ Gerenciamento de Instâncias EC2 na AWS

> Documentação técnica desenvolvida como entregável do laboratório **"Gerenciamento de Instâncias EC2"** da plataforma [DIO](https://dio.me).

---

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [O que é o Amazon EC2?](#o-que-é-o-amazon-ec2)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Criando uma Instância EC2](#criando-uma-instância-ec2)
- [Gerenciando Instâncias](#gerenciando-instâncias)
- [Segurança e Acesso](#segurança-e-acesso)
- [Boas Práticas](#boas-práticas)
- [Insights e Aprendizados](#insights-e-aprendizados)

---

## Sobre o Projeto

Este repositório documenta os conhecimentos e práticas adquiridos no laboratório de gerenciamento de instâncias EC2 da AWS, parte da formação em computação em nuvem da DIO. O objetivo é servir como material de referência para estudos e implementações futuras.

---

## O que é o Amazon EC2?

O **Amazon Elastic Compute Cloud (EC2)** é um serviço da AWS que fornece capacidade computacional escalável na nuvem. Em vez de investir em hardware físico, o EC2 permite provisionar servidores virtuais (instâncias) em minutos, pagando apenas pelo que utilizar.

**Principais vantagens:**
- **Elasticidade:** escala verticalmente ou horizontalmente conforme a demanda
- **Flexibilidade:** diversas famílias de instâncias para diferentes workloads
- **Custo-benefício:** modelo pay-as-you-go elimina ociosidade de hardware
- **Disponibilidade global:** regiões e zonas de disponibilidade ao redor do mundo

---

## Conceitos Fundamentais

### AMI (Amazon Machine Image)
Template que contém o sistema operacional, configurações e software necessários para iniciar uma instância. Pode ser pública (fornecida pela AWS ou comunidade), privada ou comprada no Marketplace.

### Tipos de Instância
As instâncias são agrupadas em famílias de acordo com o caso de uso:

| Família | Foco | Exemplos |
|---|---|---|
| `t` | Uso geral / burst | `t2.micro`, `t3.small` |
| `m` | Uso geral balanceado | `m5.large`, `m6i.xlarge` |
| `c` | Otimizada para CPU | `c5.large`, `c6g.medium` |
| `r` | Otimizada para memória | `r5.large`, `r6i.xlarge` |
| `p` / `g` | GPU / Machine Learning | `p3.2xlarge`, `g4dn.xlarge` |

### Regiões e Zonas de Disponibilidade
- **Região:** localização geográfica (ex: `us-east-1`, `sa-east-1` — São Paulo)
- **Zona de Disponibilidade (AZ):** data centers isolados dentro de uma região (ex: `sa-east-1a`)

### Key Pairs
Par de chaves criptográficas (pública/privada) usado para autenticar o acesso SSH à instância. A chave privada `.pem` é gerada uma única vez e deve ser guardada com segurança.

---

## Criando uma Instância EC2

### Passo a Passo pelo Console AWS

1. **Acessar o Console** → Serviços → EC2 → `Launch Instance`
2. **Nomear a instância** e adicionar tags descritivas
3. **Escolher a AMI** (ex: Amazon Linux 2023, Ubuntu 22.04)
4. **Selecionar o tipo de instância** (ex: `t2.micro` — elegível para o Free Tier)
5. **Configurar o Key Pair** → criar novo ou usar existente
6. **Configurar Security Group** → definir regras de entrada/saída
7. **Configurar armazenamento** → tamanho e tipo do volume EBS
8. **Revisar e lançar** → `Launch Instance`

### Free Tier
A AWS oferece **750 horas/mês** de instância `t2.micro` gratuitamente nos primeiros 12 meses — ideal para aprendizado e testes.

---

## Gerenciando Instâncias

### Estados de uma Instância

```
pending → running → stopping → stopped → terminated
                 ↘ shutting-down → terminated
```

| Estado | Descrição |
|---|---|
| `pending` | Em processo de inicialização |
| `running` | Em execução e cobrando |
| `stopped` | Desligada (sem cobrança de compute, mas cobra EBS) |
| `terminated` | Excluída permanentemente |

### Ações Comuns

| Ação | Quando usar |
|---|---|
| **Start** | Iniciar instância parada |
| **Stop** | Pausar sem perder dados (volumes EBS persistem) |
| **Reboot** | Reiniciar sem alterar o endereço IP público |
| **Terminate** | Excluir definitivamente a instância |

### Conectando via SSH

```bash
# Ajustar permissão da chave privada
chmod 400 minha-chave.pem

# Conectar à instância (substitua pelo IP público da sua instância)
ssh -i "minha-chave.pem" ec2-user@<IP-PÚBLICO>

# Para Ubuntu, o usuário padrão é 'ubuntu'
ssh -i "minha-chave.pem" ubuntu@<IP-PÚBLICO>
```

### Usuários padrão por AMI

| AMI | Usuário |
|---|---|
| Amazon Linux / Amazon Linux 2 | `ec2-user` |
| Ubuntu | `ubuntu` |
| Debian | `admin` |
| RHEL | `ec2-user` ou `root` |

---

## Segurança e Acesso

### Security Groups
Funcionam como um firewall virtual no nível da instância. As regras são **stateful** — se você permite a entrada de tráfego, a resposta é automaticamente permitida na saída.

**Regras comuns de entrada (Inbound):**

| Porta | Protocolo | Uso |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |

> ⚠️ **Evite** liberar a porta 22 para `0.0.0.0/0` em produção. Restrinja ao seu IP.

### IAM Roles para EC2
Em vez de armazenar credenciais dentro da instância, associe uma **IAM Role** a ela. Isso permite que a instância acesse outros serviços AWS (S3, RDS, etc.) com segurança, sem expor Access Keys.

---

## Boas Práticas

- ✅ **Sempre use tags** para identificar instâncias (ex: `Name`, `Environment`, `Project`)
- ✅ **Prefira IAM Roles** a credenciais hardcoded
- ✅ **Monitore com CloudWatch** — configure alertas de CPU, memória e rede
- ✅ **Use Elastic IP** se precisar de IP fixo para a instância
- ✅ **Crie snapshots** dos volumes EBS antes de alterações críticas
- ✅ **Stop, não Terminate** enquanto estiver testando para não perder configurações
- ✅ **Dimensione corretamente** — instâncias superdimensionadas geram custo desnecessário

---

## Insights e Aprendizados

### O que aprendi na prática

- O **Free Tier** da AWS é uma ferramenta poderosa para aprendizado, mas exige atenção para não ultrapassar os limites e gerar cobranças inesperadas.
- O **Security Group** é a primeira linha de defesa; configurá-lo corretamente desde o início evita vulnerabilidades desnecessárias.
- A diferença entre **Stop** e **Terminate** é crítica: terminar uma instância é irreversível e apaga os dados do volume raiz por padrão.
- **IAM Roles** são a forma correta de conceder permissões a instâncias — evitar o uso de Access Keys dentro de servidores é uma prática de segurança fundamental.
- O **EC2 Instance Connect** (conexão direta pelo console AWS) é uma alternativa prática ao SSH tradicional para acesso rápido sem precisar gerenciar chaves.

---

## 📚 Referências

- [Documentação oficial do Amazon EC2](https://docs.aws.amazon.com/pt_br/ec2/index.html)
- [Tipos de instâncias EC2](https://aws.amazon.com/pt/ec2/instance-types/)
- [AWS Free Tier](https://aws.amazon.com/pt/free/)
- [DIO - Digital Innovation One](https://dio.me)

---

*Desenvolvido como parte da formação em Cloud Computing na [DIO](https://dio.me).*
