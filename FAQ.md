```diff
- Note: autovpn2 defaults to the US servers. The Japan (JP) servers are preferred.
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

Change Line [23](https://github.com/ruped24/autovpn2/blob/b6ff9b42c81c5e04ac651d467644f9fe7c515311/autovpn2.py#L23) and 
Line [48](https://github.com/ruped24/autovpn2/blob/b6ff9b42c81c5e04ac651d467644f9fe7c515311/autovpn2.py#L48) to the country code (Uppercase) of your choice.

> How to fix my DNS leak?

Pick one of these free and public [DNS](https://www.lifewire.com/free-and-public-dns-servers-2626062) Servers.

> This is a technical question, WHY Python 2.7???! It's [EOL](https://www.python.org/dev/peps/pep-0373/#maintenance-releases) dude! :confused:

Haha, The truth is, I didn't want to fight (_choosing my battles_;) with [Python3](https://www.pythonconverter.com/)'s bytes to string conversions for this [_one-off_](http://www.wtfpl.net) script.

> What about Python3.x compatibility and security going forward?

Personally, I compile my Python 2.x standalone scripts to a Linux [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) 64-bit LSB  executable using [Nuitka](http://nuitka.net/). 

You can find a complied  x86_64 binary executable under [release](https://github.com/ruped24/autovpn2/releases/tag/v1.0).

The created binary executes independent of a Python installation.

> What's with the name and the "2"?

I wrote this as a drop in replacement for the original [autovpn](https://en.kali.tools/?p=418) written in [Go](https://en.wikipedia.org/wiki/Go_(programming_language)), that's now in Github's [Digital Haven](https://github.com/adtac/autovpn).

The "2" is to not conflict with the original script if installed on said system. 

> How safe are free VPN services?

Well, I'll leave you with [this](https://lmgtfy.com/?q=How+safe+are+free+VPN+services%3F).