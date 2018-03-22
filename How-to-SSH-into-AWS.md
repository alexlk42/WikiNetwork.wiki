
The general command to SSH into one of our AWS instances is the following:

```
ssh -I <key-pair.pem> <AWS instance URL>
```

As you can see, you will need a key pair file to gain access. We will have to figure out how to distribute these among the group in a secure way. The other option is to designate one (or two) people who will be responsible for deploying, so everyone won't need the key pair.