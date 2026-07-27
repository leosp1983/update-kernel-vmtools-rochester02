Objetivo


Atualizar o VMTools e/ou Atualizar o Kernel e o Hardware da Maquina



=======================================================================

Legenda


Ansible -> VCenter em caso de VMTools
Ansible -> Maquina -> VCcenter
=======================================================================

Funções


Loga no VCenter
Seleciona a Maquina
Atualiza o VMTools pela UI do VCenter

Loga na Maquina
Atualiza o Kernel e o RedHat Release
Atualiza o Hardware
Reboota a maquina

=======================================================================

Inventário

Servidor de apoio (Controller Node Ansible) - 10.18.0.233
Servidor de apoio (Execution Node Ansible) - 10.18.0.237
vCenter-A / vCenter-B / vCenter-B2
Servidor

=======================================================================

Uso

```bash
ansible-playbook update.yml -e "grupo=vmtools" --ask-vault-pass
```

=======================================================================

Segurança

- `group_vars/all.yml` já está protegido com Ansible Vault — mantido como está; descriptografe com `ansible-vault view/edit` usando a senha correta antes de editar.
- Os hostnames reais dos três vCenters (`rochester01/02.orizon.local`, `sintra01.orizon.local`) genericizados, consistente com o mapeamento já usado em outros projetos desta migração, incluindo o projeto irmão `update-kernel-vmtools-rochester01`.
- Hostnames com o prefixo real da empresa embutido (`ORZASOPDEV01`, `ORZASOPHML01`, `ORZASSIHML01/02`) genericizados.
- Dois IPs internos reais citados no README original (`172.18.0.233`, `172.18.0.237`) genericizados para `10.18.0.233`/`10.18.0.237`.
- **Decisão de escopo**: o arquivo `inventory` contém um inventário extenso de hostnames reais do parque de servidores, em sua maioria codinomes de cidades europeias sem o nome da empresa embutido — mantidos como estão, mesmo raciocínio já aplicado no projeto irmão `update-kernel-vmtools-rochester01`.
