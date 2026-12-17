# This app does not have a UI

So well then how does it work? Well it is supposed to ran as a command
with the help of a [terminal](https://en.wikipedia.org/wiki/Terminal_emulator)

## How do I run this?

TLDR, open one of these

- If you are on [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)
then open [powershell](https://en.wikipedia.org/wiki/PowerShell)

- If you are on [MacOS](https://en.wikipedia.org/wiki/MacOS)
then open [terminal](https://en.wikipedia.org/wiki/Terminal_(macOS))

- If you are on [a linux distro](https://en.wikipedia.org/wiki/Linux_distribution)
then you probably alreday know what to do

## Go to the folder that conatins this repo

Let us assume that you downloaded this repo in your downloads folder
within a folder called mdv

Now we run a command to take us there

- If you are on linux or MacOS: `cd ~/Downloads/mdv`
- If you are on Windows: `cd "$HOME\Downloads"`

## Check that it worked

To check we will simpally list the files in the folder and make sure
all that needs to be in there is in there

Just run `ls`

## Now we compile the app

> [!NOTE]
> Make sure that [go](https://go.dev) is downloaded and added to [PATH](https://en.wikipedia.org/wiki/PATH_(variable)).
The standerd installer should automatically do this but in case it doesnt, do check youtube

Run this to compile the app

```sh
go build -ldflags='-s -w' -o mdv .
```

## Now run the app!

- For linux and MacOS: `./mdv README.md`
- For Windows: `.\mdv README.md`

---

_Man do I hate Windows_
