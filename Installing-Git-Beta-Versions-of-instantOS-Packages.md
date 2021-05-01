# Methods
- [ibuild way](#ibuild-method) - faster way to install, but more difficult to make changes. Use if you just want to get all the latest features (and bug fixes).
- [manual way](#manual-method) - not as fast or easy, but better for making changes. Use if you want to make your own code.

Notes:
- Everything like `this` is a command and should be done in a terminal (super+enter)
- `ibuild` can be shortened to `i`

# ibuild Method
For this method, you need to install development tools if you haven't already (settings > instantOS > instantOS development tools)

- `ibuild install <package name>` - where `<package name>` is the name of the repo you want to install from, or alternatively 
- `ibuild install` to get an fzf menu of all packages you can install


# Manual Method

## Step 1 - Cloning
First you need to clone the repo you want to install

There are two ways of doing this

1. `git clone <repo>` - replace `<repo>` with the full url to the repository you want to build (ex `git clone https://github.com/instantOS/instantwm` for instantWM)
2. `ibuild clone <repo name>` - replace `<repo name>` with the instantos repo name (ex `ibuild clone instantwm` for instantwm)
	- Needs development tools to be installed (settings > instantOS > instantOS development tools)

After cloning, `cd` into the new directory (`cd <repo name>`)

## Step 2 - Building and Installing
This differs by repository, and as instantOS is still in beta and there is no consistent format for installation, these steps may change.
### [instantASSIST](/instantOS/instantASSIST)
```sh
sudo ./install.sh
```
### [instantWM](/instantOS/instantWM), [instantMENU](/instantOS/instantMENU)
```sh
./build.sh
```
### [st-instantos](/instantOS/st-instantos), [instantSETTINGS](/instantOS/instantSETTINGS), [instantSHELL](/instantOS/instantSHELL), [instantLOCK](/instantOS/instantLOCK), [islide](/instantOS/islide)
```sh
sudo make install
```
### [instantTOOLS](/instantos/instantTOOLS), [instantNOTIFY](/instantOS/instantNOTIFY)
```sh
./install.sh
```