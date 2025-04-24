Welcome to the NetDAQ wiki!

The service manual (p. 5-13) describes the versions as follows (thanks @fenugrec):
```
<versions> = MMx.x MBx.x F/PAx.x ABx.x D0x.0x LMxx.xx
	- MM is for outguard main software
	- MB is for outguard boot monitor software
	- FA is for 2645A inguard (A/D) main software
	- PA is for 2640A inguard (A/D) main software
	- BA is for inguard boot software
	- D is for display microprocessor software
	- LM is for FPGA logic
```

Version info [b'2640A', b'MM02.00', b'BM02.08', b'PA01.00', b'BA00.09']
LC version [b'LC01.00']
Version info [b'2645A', b'MM02.00', b'BM02.08', b'FA01.02', b'BA00.09']
LC version [b'LC01.00']

The below table lists version combinations seen in the wild:

| Model | Outguard main | Outguard boot monitor | Inguard main | Inguard boot | FPGA logic | Source |
|-------|---------------|-----------------------|--------------|--------------|------------|--------|
| 2640A | MM02.00       | BM02.08               | PA01.00      | BA00.09      | LC01.00    | @fenugrec |
| 2640A | MM92.02       | BM02.08               | PA01.00      | BA00.09      | LC01.00    | [#67](https://github.com/Doridian/NetDAQ/issues/67#issuecomment-2814131643) |
| 2645A | MM02.00       | BM02.08               | FA01.02      | BA00.09      | LC01.00    | @Doridian |