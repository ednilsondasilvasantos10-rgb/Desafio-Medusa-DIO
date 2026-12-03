# Desafio-Medusa-DIO
Aulas Dio
Preparar as wordlists simples
<img width="552" height="386" alt="image" src="https://github.com/user-attachments/assets/c9b07512-d7e8-48ad-b9df-69b33a5bf765" />
Força bruta em FTP (porta 21)
<img width="937" height="847" alt="image" src="https://github.com/user-attachments/assets/0c5d0d7c-fa91-47d0-bd82-d0222c8bb879" />
<img width="922" height="487" alt="image" src="https://github.com/user-attachments/assets/7188c513-ca8a-4c8f-8f76-6b3af4a58aae" />
Automação em formulário Web (DVWA)
<img width="1567" height="525" alt="image" src="https://github.com/user-attachments/assets/f3d6d20d-672d-47e0-aeb1-bbbad34c2ba5" />
<img width="1471" height="857" alt="image" src="https://github.com/user-attachments/assets/5f2cbd11-3d23-40d2-ac8a-3adf049b5c7b" />
Enumeração e Password Spraying em SMB (portas 139/445)
<img width="1110" height="592" alt="image" src="https://github.com/user-attachments/assets/784555a9-a7ce-4962-93a5-4f8004d3a722" />
<img width="917" height="725" alt="image" src="https://github.com/user-attachments/assets/801fba3a-89e7-4058-a6e5-af1725775074" />
<img width="777" height="602" alt="image" src="https://github.com/user-attachments/assets/522820d4-67ca-41f9-b5f4-df2d439366cb" />
<img width="927" height="766" alt="image" src="https://github.com/user-attachments/assets/c5e83196-b09c-453e-bafc-9f1c30d9e926" />
<img width="957" height="307" alt="image" src="https://github.com/user-attachments/assets/d1cba2af-e9be-4dcc-95f2-5ac8c02cda38" />
# Simulação de Ataques de Força Bruta e Mitigação com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da DIO com o objetivo de configurar um ambiente isolado de laboratório, executar testes controlados de força bruta e *password spraying* em serviços de rede e aplicação web, validar acessos e propor medidas defensivas.

## 1. Arquitetura do Ambiente de Laboratório

* **Virtualizador:** Oracle VirtualBox (rede isolada *Host-Only* `192.168.56.0/24`)
* **Máquina Atacante:** Kali Linux (`192.168.56.102`)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)

### Reconhecimento Inicial (Nmap)
Comando utilizado para identificar serviços ativos no alvo:
```bash
nmap -sV -p 21,22,80,443,139,445 192.168.56.101








