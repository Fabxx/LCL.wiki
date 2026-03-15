# Preliminary Steps

- Download retroarch from their website: https://www.retroarch.com/?page=platforms
  - Be careful to choose the correct release for your platform.

- Install retroarch on a path of your preference.

- Open retroarch, then go to **Settings > driver > menu driver**. Change the menu to **XMB**
  - press ESC to exit then reboot retroarch to apply the changes

<img src="https://github.com/Fabxx/LCL/blob/main/wiki_assets/01.Menu%20Driver.png?raw=true" alt="Menu Driver" width="500" height="500"/><br>

- Go to **Online Updates** then apply the following options:
  - **Update Resources**
  - **Update controller profiles**
  - **Update cheats**
  - **Update databases**
  - **Update thumbnails**
  - **Update slang shaders**

<img src="https://github.com/Fabxx/LCL/blob/main/wiki_assets/02.Update%20Settings.png?raw=true" alt="Update Settings" width="500" height="500"/><br>

# Cores Installation

- Download the LCL release in the <a href="https://github.com/Fabxx/LCL/releases/tag/3.0">Releases Section</a>
  - If on **Linux**, you have to check what SSL backend you have, to do so execute the following command: **curl -V**
    - The system will either output **libcurl/x.x.x OpenSSL/x.x.x** or **libcurl/x.x.x GnuTLS/x.x.x**
    - Then download the corresponding SSL backend release
  - If on **Windows**, there are two releases compiled with either **MSVC** compiler or **MinGW** compiler.
    - These should not make a difference at all, but i personally recommend using the **MSVC** release.

<img src="https://github.com/Fabxx/LCL/blob/main/wiki_assets/03.Release%20Section.png?raw=true" alt="Update Settings" width="300" height="400"/><br>

- Then extract the content of the archive as it is in the **root directory of retroarch**