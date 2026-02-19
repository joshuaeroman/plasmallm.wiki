Have a useless Copilot key on your Laptop? Now you can let it do what it was born to do - a fast and easy way to control your computer and ask an assistant questions from a real desktop operating system.

Technically you should be able to set it as a keyboard shortcut like any other key. Perhaps on some machines it's no issue (in which case, why are you looking at this wiki page?). On my Asus laptop, the Copilot key is received by KDE as this chord: Super+L, Shift+L, XF86TouchpadOff. To resolve this we need to remap it to something else.

* Download [Input Remapper](https://github.com/sezanzeb/input-remapper/)

Then record the button press of your Copilot key and assign it an output key. I used KEY_F24. Once you have an output key assigned, ensure Autoload is enabled and you should then be able to set the shortcut key as expected in the PlasmaLLM settings.

On my machine without a Copilot key, I use Super+L Shift+L - convenient for one hand use and doesn't conflict with anything I know of.