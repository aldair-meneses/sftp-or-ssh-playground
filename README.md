# FTPS OR SSH PLAYGROUND

Esse repositório tem o intituito de subir uma imagem Docker preparada para receber conexões SSH e FTP, simulando uma VPS com Ubuntu 24.04.

## Comandos

### Subir o ambiente

```sh
docker compose up -d --build
```

### Conectar-se a máquina via SSH

```sh
ssh tester@localhost -p 2222
# Digite a senha: admin
```

### Conectar-se a máquina via FTP (FTP/SFTP)

```sh
ssh localhost 2222
```

## Usuário tester

O usuário tester é um usuário sudo e a senha do usuário é `admin`.

## Troubleshooting

Em caso de acontecer esse erro ao tentar conectar no shh, e que geralmente ocorre ao reconstruir o ambiente:

```sh
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:...
Please contact your system administrator.
Add correct host key in /home/user/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/user/.ssh/known_hosts:102
  remove with:
  ssh-keygen -f "/home/user/.ssh/known_hosts" -R "[localhost]:2222"
Host key for [localhost]:2222 has changed and you have requested strict checking.
Host key verification failed.
``` 

Remove a chave antiga com esse comando:

```sh
ssh-keygen -f "$HOME/.ssh/known_hosts" -R "[localhost]:2222"
```

E em seguida, tente conectar-se novamente:

```sh
ssh tester@localhost -p 2222
# Digite a senha: admin
```
