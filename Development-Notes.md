# load any KELF from anywhere on memcard

```c
        char arg0[20], arg1[20], arg2[20], arg3[40];
        char *args[4] = {"-m rom0:SIO2MAN", "-m rom0:MCMAN"", "-m rom0:MCSERV", arg3};
        sprintf(arg3, "-x %s", kelfpath);
        argc = 4;
        CleanUp();
        LoadExecPS2("moduleload", argc, args);
```