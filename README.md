# Explica-o-e-entendimento-
Diário de explicação entendimento sobre ataques cibernético..
Diário de Aprendizado: Simulação de Ameaças e Defesa Cibernética

# Visão Geral
Este projeto documenta o estudo prático sobre o funcionamento de malwares de sequestro de dados (Ransomware) e espionagem (Keylogger), utilizando Python em ambiente controlado, com foco primordial na compreensão de estratégias de mitigação e defesa.

# Compreensão Teórica

# Ransomware
A análise demonstrou como algoritmos de criptografia simétrica, como o Fernet, podem ser utilizados de forma maliciosa para bloquear o acesso a arquivos de usuários. O vetor crítico reside na chave de cifragem: sem ela, a recuperação dos dados torna-se inviabilizada. A simulação evidenciou a importância de rotinas de backup e da detecção precoce de processos de leitura e escrita em massa.

# Keylogger
Este tipo de ameaça explora a captura de eventos de entrada (keystrokes). A implementação estudada utiliza bibliotecas de monitoramento de sistema para registrar digitações em arquivos locais, que são posteriormente exfiltrados. O risco aumenta drasticamente com técnicas de persistência e ofuscação que ocultam a execução do script em segundo plano.

# Estratégias de Defesa e Prevenção
A proteção eficaz contra essas ameaças exige uma abordagem em camadas:

1. **Defesa Ativa (Antivírus e EDR):** Monitoramento comportamental capaz de identificar e bloquear comportamentos suspeitos, como a tentativa de criptografia rápida ou conexões não autorizadas para exfiltração de dados.
2. **Controle de Acesso e Privilégio Mínimo:** Restringir permissões de execução impede que scripts maliciosos tenham acesso irrestrito ao sistema de arquivos.
3. **Segurança de Rede (Firewall):** Bloqueio de tráfego de saída não reconhecido, dificultando o envio de dados capturados para servidores de comando e controle.
4. **Conscientização:** A engenharia social é frequentemente a porta de entrada; o treinamento contínuo contra phishing é a primeira linha de defesa.

# Conclusão
A realização desta atividade prática evidenciou que a melhor forma de combater ameaças digitais é compreender sua mecânica. A segurança da informação depende da implementação rigorosa de boas práticas de backup, atualização de sistemas e monitoramento constante.
