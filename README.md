🖥️ PHP System Monitor

Um dashboard leve e minimalista para monitorização de recursos de hardware em tempo real. Este projeto foi criado para demonstrar a integração entre o Backend PHP Nativo e as métricas do sistema operacional (Linux/Windows), eliminando a necessidade de frameworks pesados.

🔗 Ver Demonstração Visual (Nota: A demo utiliza dados simulados via JS; a versão PHP requer execução em servidor).

🎯 Objetivo do Projeto

O objetivo principal é fornecer uma interface de leitura rápida para administradores de sistemas e entusiastas de infraestrutura. O sistema foca em três pilares:

Performance: Sem dependências externas ou bibliotecas pesadas.

Transparência: Leitura direta de ficheiros do sistema (como /proc/meminfo no Linux).

Hardware-Centric: Foco total na saúde física da máquina (CPU, RAM e Armazenamento).

🛠️ Stack Tecnológica

Backend: PHP 8.x (utilizando shell_exec e processamento de strings nativo).

Frontend: HTML5, Tailwind CSS (para design moderno e responsivo).

Interatividade: Vanilla JavaScript (Fetch API para atualizações assíncronas sem reload).

Ícones: Lucide Icons.

🚀 Funcionalidades

Monitorização de CPU: Exibição da carga de processamento e Load Average.

Gestão de Memória: Visualização de RAM total, em uso e em cache.

Estado de Armazenamento: Monitorização de partições e espaço disponível em disco.

Terminal de Logs: Log em tempo real das requisições feitas ao servidor.

Design Responsivo: Adaptado para telemóveis, tablets e desktops.

⚙️ Como Funciona (Lógica Técnica)

O projeto utiliza o PHP como uma ponte para o hardware:

O JavaScript faz uma requisição GET para um script PHP a cada X segundos.

O PHP executa comandos nativos do sistema:

Linux: cat /proc/loadavg, free -m, df -h.

Windows: wmic cpu get loadpercentage.

Os dados são tratados, convertidos em formato JSON e enviados de volta para o Frontend.

O DOM é atualizado dinamicamente sem necessidade de recarregar a página.

📥 Instalação e Requisitos

Para rodar este projeto com dados reais do teu sistema:

Requisitos: Servidor Apache/Nginx com PHP instalado.

Configuração: Certifica-te de que a função shell_exec ou exec não está desativada no teu php.ini.

Clone o repositório:

git clone [https://github.com/SEU_USUARIO/php-system-monitor.git](https://github.com/SEU_USUARIO/php-system-monitor.git)


Execução: Move os ficheiros para a tua pasta pública (www ou public_html) e acede via browser.

👤 Autor

[Teu Nome] - Full Stack Developer & Técnico de Hardware.

LinkedIn: [Link para o teu LinkedIn]

Este projeto faz parte do meu portfólio de competências Core Web e Infraestrutura.
