Category: Cryptography

Description:
> Someone or something stuck a random flyer on your space ship that reads:
> >cslcehesehft ohrumvc zmvm scmk ht ptohmte ehbmc mxmt eufsju eumq pvm dshem mpchgq lvfymt zheu nsce p rmtohg ptk rprmv, fv bfvm vmomtegq lq ofbbft ofbrsemvhwmk effgc. qfsv ymq hc: zumt_kf_zm_jme_ef_eum_upvk_cesii

#### Write-up
---
This challenge can be solve using substitution decipher, Use tools like: https://www.dcode.fr/monoalphabetic-substitution

Paste the cipher text there, and you can see the plain text:
```
SUBSTITUTION CIPHERS WERE USED IN ANCIENT TIMES EVEN THOUGH THEY ARE QUITE EASILY BROKEN WITH JUST A PENCIL AND PAPER, OR MORE RECENTLY BY COMMON COMPUTERIZED TOOLS. YOUR KEY IS: WHEN_DO_WE_GET_TO_THE_HARD_STUFF
```

Because the ciphertext is lowercase, then the flag should be in lowercase as well

**Flag:**
```
when_do_we_get_to_the_hard_stuff
```
