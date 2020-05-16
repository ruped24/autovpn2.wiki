```diff
- Note: autovpn2 script defaults to the US servers. The Japan (JP) servers are preferred.
```

## [Excellent Firefox Privacy Add-ons](https://www.privacytools.io/browsers/#addons)

## Frequently Asked Questions

> The default USA (**US** [:us:](https://en.wikipedia.org/wiki/United_States)) servers seems to be slow to me, which country is the fastest?
 
In "my" testing, Japan (**JP** [:jp:](https://en.wikipedia.org/wiki/Japan)) or Korea Republic (**KR** [:kr:](https://en.wikipedia.org/wiki/South_Korea)) servers seems to be "faster". 

Your mileage may vary (YMMV).

> ALL these servers seems slow.  Is there another "free" VPN that's faster?

That's a tough one to answer. I think [VPNBook](https://www.vpnbook.com/) is "faster", YMMV.

The VPNBook auto-login script can be found [here](https://bitbucket.org/ruped24/autovpnbook/src/master/).

> Can I change the default country code?

![#ffff00](https://placehold.it/15/ffff00/000000?text=+) Yes, you can change the default [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) standard code in the script.

Change Line [21](https://github.com/ruped24/autovpn2/blob/51fa93dffa1f1ad8c7bfa2364215afa7276f36fd/autovpn2.py#L21) and 
Line [40](https://github.com/ruped24/autovpn2/blob/ea2bb16f9f58872c4fbc1bd7304434b2e4f776c6/autovpn2.py#L40) to the country code (Uppercase) of your choice.

> This is a technical question, WHY Python 2.7???! It's [EOL](https://www.python.org/dev/peps/pep-0373/#maintenance-releases) dude! :confused:

Haha, The truth is, I didn't want to fight (_choosing my battles_;) with [Python3](https://www.pythonconverter.com/)'s bytes to string conversions for this [_one-off_](http://www.wtfpl.net) script.

> What about Python3.x compatibility and security going forward?

Personally, I compile my Python 2.x standalone scripts to a Linux [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) 64-bit LSB  executable using [Nuitka](http://nuitka.net/).

To compile autovpn2.py to a Linux ELF binary:

 E.g.`$ apt install nuitka` then `$` [nuitka](http://nuitka.net/doc/user-manual.html) `--standalone autovpn2.py`. 

Then I run strip against said file. `$ strip autovpn2.exe` then `mv autovpn2.exe autovpn2`

> What's with the name and the "2"?

I wrote this as a drop in replacement for the original [autovpn](https://en.kali.tools/?p=418) written in [Go](https://en.wikipedia.org/wiki/Go_(programming_language)), that's now in Github's [Digital Haven](https://github.com/adtac/autovpn).

The "2" is to not conflict with the original script if installed on said system. 

> How safe are free VPN services?

Well, I'll leave you with [this](https://lmgtfy.com/?q=How+safe+are+free+VPN+services%3F).