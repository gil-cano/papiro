# iTerm2

![iTerm2](https://img.shields.io/homebrew/cask/v/iterm2)
![Zsh](https://shields.io)
![Homebrew](https://shields.io)

[iTerm2](http://www.iterm2.com) es un remplazo de la Terminal de Apple.

## Instalación

```zsh
brew install --cask  iterm2
```

| Teclas  | Descripción       |
| :---    | ---               |
| ⌘ ⏎     | pantalla completa |
| ⌘ D     | divide la terminal verticalmente |
| ⌘ ⇧ D   | divide la terminal horizontalmente |
| ⌘ ⌥ UP  |cambia de terminal |
| ⌘ /     | resalta la posición del cursos |

> [!TIP]
> El archivo `.zprofile` se ejecuta una vez al inicio de sessión y se usa para configurar variables de ambiente y configuración heredada por todos las terminales.
> El archivo `.zshrc` se ejecuta para cada pestaña o ventana y se usa para personalizar el entorno de la terminal.


## Apariencia

<img src="_static/iterm2_appearance.png" alt="Term2 (Appearance)" width="600">


## Ventanas y Pestañas

En [iTerm2](http://www.iterm2.com) podemos configurar en que directorio se abriran las nuevas ventanas o pestañas.

<img src="_static/iterm2_general.png" alt="Term2 (General)" width="600">

<img src="_static/iterm2_general_advance.png" alt="iTerm2 (General Advance)" width="600">


## Dimensiones de terminal

Una ventana comoda es de 125 x 25

<img src="_static/iterm2_window.png" alt="iTerm2 (Window)" width="600">


## Tema

Catppuccin para [iTerm](https://github.com/catppuccin/iterm)

- Download your preferred flavor(s) from [colors/](https://github.com/catppuccin/iterm/tree/main/colors)
- Select the Profiles tab and select your profile to edit.
- Navigate to the Colors section > Color Preset > Import.
- Select the file(s) downloaded in step 1.
- Click on Color Presets again to choose your flavor.

<img src="_static/iterm2_theme.png" alt="catppuccin-mocha for iTerm2 " width="600">


## Colores

Para que `ls` liste los archivos y direcorios con colores se agrega al archivo `.zshrc`.

```zsh
# TERMINAL COLORS

# Enable colored output for ls
export CLICOLOR=1
# Configure file and directory colors for Catppuccin Mocha
export LSCOLORS=ExGxFxDxBxegedabagaced
```

## prompt

### git

Para mostrar la rama de git en el prompt usamos el script `git-prompt.sh` que indica lo siguiente:

> [!NOTE]
> ```verbatim
>  This script allows you to see repository status in your prompt.
>
> To enable:
>
>    1) Copy this file to somewhere (e.g. ~/.git-prompt.sh).
>    2) Add the following line to your .bashrc/.zshrc/.profile:
>        . ~/.git-prompt.sh   # dot path/to/this-file
>    3) Change your PS1 to call __git_ps1 as
>        command-substitution:
>        Bash: PS1='[\u@\h \W$(__git_ps1 " (%s)")]\$ '
>        ZSH:  setopt PROMPT_SUBST ; PS1='[%n@%m %c$(__git_ps1 " (%s)")]\$ '
>        the optional argument will be used as format string.
> ```


```zsh
cp /opt/homebrew/opt/git/etc/bash_completion.d/git-prompt.sh ~/.git-prompt.sh
```

Agregamos al archivo `.zprofile`

```zsh
. ~/.git-prompt.sh
```

Agregamos al archivo `.zshrc`

```zsh
# GIT PROMPT CONFIGURATION

# Show Git working tree status
export GIT_PS1_SHOWDIRTYSTATE=1
export GIT_PS1_SHOWSTASHSTATE=1
export GIT_PS1_SHOWUNTRACKEDFILES=1

# Enable Zsh prompt command substitution
setopt PROMPT_SUBST

# Configure Zsh prompt with Catppuccin Mocha colors
PROMPT='%(?.%F{#A6E3A1}.%F{#F38BA8})%n%f@%F{#CBA6F7}%m%f %F{#89B4FA}%1~%f %F{#F9E2AF}$( __git_ps1 "(%s)")%f %F{#F9E2AF}%#%f '
```

### pyenv

```zsh
# PYENV CONFIGURATION

# pyenv configuration for Zsh for Apple Silicon Macs
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$(brew --prefix pyenv)/bin:$PATH"
eval "$(pyenv init - zsh)"

# Prevent pyenv from adding its own virtualenv prompt prefix
export VIRTUAL_ENV_DISABLE_PROMPT=1
# Enable auto-activation of pyenv virtualenvs
eval "$(pyenv virtualenv-init -)"
```

### Python version

```zsh
# ZSH PROMPT - CATPPUCCIN MOCHA

# Print the nearest folder, from $PWD upwards, that contains the given path
_find_up() {
    local dir="$PWD"
    while true; do
        if [[ -e "$dir/$1" ]]; then
            echo "$dir"
            return
        fi
        [[ "$dir" == "/" ]] && return 1
        dir="${dir:h}"
    done
}

# Find the active venv or nearest .venv
_python_venv_path() {
    if [[ -n "$VIRTUAL_ENV" ]]; then
        echo "$VIRTUAL_ENV"
        return
    fi
    local dir
    dir="$(_find_up .venv/pyvenv.cfg)" || return 1
    echo "$dir/.venv"
}

# Print the venv path only when the venv was created by uv
_uv_venv_path() {
    local venv
    venv="$(_python_venv_path)" || return 1
    grep -q '^uv = ' "$venv/pyvenv.cfg" 2>/dev/null || return 1
    echo "$venv"
}

# Print the Python version (e.g. 3.14.9) when the venv was created by uv
_uv_python_version() {
    local venv version
    venv="$(_uv_venv_path)" || return 1
    version="$("$venv/bin/python" --version 2>&1)"
    echo "${version#Python }"
}

# Print the active virtualenv name and Python version (e.g. cdim6:3.12.10)
_pyenv_python_version() {
    [[ -n "$VIRTUAL_ENV" ]] || return 1
    local version
    version="$(python --version 2>&1)"
    echo "${VIRTUAL_ENV:t}:${version#Python }"
}

# Display Python environment (uv or pyenv)
python_env_prompt() {
    local version
    if version="$(_uv_python_version)"; then
        echo "%F{#A6E3A1}(%F{#89DCEB}uv%F{#A6E3A1} ${version})%f "
    elif version="$(_pyenv_python_version)"; then
        echo "%F{#A6E3A1}(${version})%f "
    fi
}

# Enable Zsh prompt command substitution
setopt PROMPT_SUBST

# Configure Zsh prompt with Catppuccin Mocha colors
PROMPT='%(?.%F{#A6E3A1}.%F{#F38BA8})%n%f@%F{#CBA6F7}%m%f %F{#89B4FA}%1~%f $(python_env_prompt)%F{#F9E2AF}$( __git_ps1 "(%s)")%f %F{#F9E2AF}%#%f '
```

### Plone version

```zsh
# Print the Plone version (e.g. 6.1.6) installed in a uv venv
_uv_plone_version() {
    local venv
    local -a dists
    venv="$(_uv_venv_path)" || return 1
    dists=("$venv"/lib/python3.*/site-packages/[Pp]roducts[._][Cc][Mm][Ff][Pp]lone-*.dist-info(N))
    (( ${#dists} )) || return 1
    local version="${${dists[1]:t}#*-}"
    echo "${version%.dist-info}"
}

# Print the Plone version (e.g. 6.1.7) used by a buildout, read from the
# egg paths in its bin/ scripts (bin/instance or ZEO bin/zeoclient*, ...)
_buildout_plone_version() {
    local root version
    root="$(_find_up buildout.cfg)" || return 1
    local -a scripts=("$root"/bin/*(N.))
    (( ${#scripts} )) || return 1
    version="$(grep -h -o -m1 -E '[Pp]roducts[._][Cc][Mm][Ff][Pp]lone-[0-9][^-/]*' "${scripts[@]}" 2>/dev/null | head -1)"
    [[ -n "$version" ]] || return 1
    echo "${version#*-}"
}

# Display Plone version (uv or buildout)
plone_prompt() {
    local version
    if version="$(_uv_plone_version)"; then
        echo "%F{#89B4FA}(Plone ${version})%f "
    elif version="$(_buildout_plone_version)"; then
        echo "%F{#89B4FA}(Plone ${version})%f "
    fi
}

# Enable Zsh prompt command substitution
setopt PROMPT_SUBST

# Configure Zsh prompt with Catppuccin Mocha colors
PROMPT='%(?.%F{#A6E3A1}.%F{#F38BA8})%n%f@%F{#CBA6F7}%m%f %F{#89B4FA}%1~%f $(python_env_prompt)$(plone_prompt)%F{#F9E2AF}$( __git_ps1 "(%s)")%f %F{#F9E2AF}%#%f '
```

## oh-my-posh

Instalamos [oh-my-posh](https://ohmyposh.dev/)

```zsh
brew install oh-my-posh
```

Agregamos la siguiente linea al archivo `.zshrc`:

```zsh
eval "$(oh-my-posh init zsh)"
```
Una vez agregado, recargamos el profile para que se vean los cambios.

```shell
exec zsh
```
para cambiar el tema del prompt indicamos el archivo de configuración:

```shell
mkdir ~/.config/ohmyposh
cp $(brew --prefix oh-my-posh)/themes/space.omp.json ~/.config/ohmyposh
```

tema Catppuccino

```zsh
cp /opt/homebrew/opt/oh-my-posh/themes/catppuccin_mocha.omp.json ~/.config/ohmyposh
```

actualizamos el archivo `.zshrc`

```zsh
eval "$(oh-my-posh init zsh --config ~/.config/ohmyposh/catppuccin_mocha.omp.json)"
```

### python and Plone segments

```zsh
# Detect Python environment and prepare Oh My Posh variables
# The important part is the function name set_poshcontext.
# Oh My Posh calls this from its precmd hook before rendering the prompt.
set_poshcontext() {
    local version
    unset POSH_PYTHON_LABEL POSH_PLONE_VERSION
    if version="$(_uv_python_version)"; then
        export POSH_PYTHON_LABEL="uv ${version}"
    elif version="$(_pyenv_python_version)"; then
        export POSH_PYTHON_LABEL="${version}"
    fi
    if version="$(_uv_plone_version)"; then
        export POSH_PLONE_VERSION="${version}"
    elif version="$(_buildout_plone_version)"; then
        export POSH_PLONE_VERSION="${version}"
    fi
}
```

segments

```json
{
  "palette": {
    "plone": "#0083BE"
  },
  "blocks": [
    {
      "segments": [
        {
          "foreground": "p:plone",
          "template": "{{ if .Env.POSH_PLONE_VERSION }}Plone {{ .Env.POSH_PLONE_VERSION }} {{ end }}",
          "style": "plain",
          "type": "text"
        },
        {
          "foreground": "p:green",
          "options": {
              "display_mode": "context",
              "fetch_virtual_env": true,
              "home_enabled": false,
              "tooling": [
                "uv",
                "pyenv",
                "python3",
                "python"
              ]
            },
          "template": "{{ if .Env.POSH_PYTHON_LABEL }}\ue235 {{ .Env.POSH_PYTHON_LABEL }} {{ end }}",
          "style": "plain",
          "type": "python"
        }
      ]
    }
  ]
}
```
## Tipo de letra

### Maple Mono

[Maple Mono](https://font.subf.dev/en/)

```shell
brew search font-maple
```

```shell
brew install --cask font-maple-mono-normal-nf
```

```shell
brew list --casks
```

En iTerm2 :menuselection:`Preferences --> Profiles --> Text` seleccionamos el tipo de letra.

<img src="_static/iterm2_font.png" alt="iFont for iTerm2" width="600">

Para probar algunos caracteres en la terminal:

```shell
echo "\ue0b0 \u00b1 \ue0a0 \u27a6 \u2718 \u26a1 \u2699"
```


### Source Code Pro

[Source Code Pro](https://github.com/adobe-fonts/source-code-pro) es un tipo de letra para programadores.

Se instala con brew

```shell
brew install --cask font-source-code-pro
```

### Nerd Fonts

`Nerd Fonts <http://nerdfonts.com>`_

```shell
brew install --cask font-fira-code-nerd-font
brew install --cask font-jetbrains-mono-nerd-font
brew list
```


```
# uv python install 3.13.18
# ls .local/share/uv/python
```

## Salto de palabras

En iterm2 selccionamos :menuselection:`Preferences --> Profiles --> Keys --> load preset --> Natural Text Editing`.


| Teclas  | Descripción       |
| :---    | ---               |
| ⌘ →     | envia el cursos al inicio de la siguiente palabra |
| ⌘       | envia el cursos al inicio de la palabra anterior |


## Python, Plone

Cuando iniciamos una instancia de Plone marca el error

```zsh
ValueError: unknown locale: UTF-8
```

Hay dos maneras de solucionar esto:

- agregar al archivo en el archivo :file:`.zprofile`

```console
# iTerm2 fixes
# zsh: character not in range
# Plone: ValueError: unknown locale: UTF-8
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```

O en :menuselection:`Preferencias --> Perfil --> Terminal`  solicitar que no se asigne la variable de localización de manera automática (ver imagen)


.. image:: _static/item2_locale.png
   :alt: iTerm2 (Locale)
   :width: 80%




Temas
-----

Editamos el archivo :file:`.zshrc` para definir el tema

.. code-block:: shell

    ZSH_THEME="agnoster"



Plugins
-------

git
~~~

Completa con tab los comandos de git

zsh-syntax-highlighting
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: shell

   git clone https://github.com/zsh-users/zsh-syntax-highlighting.git "$ZSH_CUSTOM/plugins/zsh-syntax-highlighting"

.. code-block:: shell

   plugins = (
      colored-man-pages
      git
      pipenv
      python
      zsh-syntax-highlighting
   )

zsh-autosuggestions
~~~~~~~~~~~~~~~~~~~

.. code-block:: shell

   git clone https://github.com/zsh-users/zsh-autosuggestions "$ZSH_CUSTOM/plugins/zsh-autosuggestions"

.. code-block:: shell

   plugins = (
      git
      zsh-autosuggestions
   )


zsh-history-substring-search
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: shell

   git clone https://github.com/zsh-users/zsh-history-substring-search.git "$ZSH_CUSTOM/plugins/zsh-history-substring-search"

.. code-block:: shell

   plugins = (
      git
      history-substring-search
   )

Bibliografía
------------

* `What is ZSH, and Why Should You Use It Instead of Bash? <https://www.howtogeek.com/362409/what-is-zsh-and-why-should-you-use-it-instead-of-bash/>`_
* `You’re Missing Out on a Better Mac Terminal Experience <https://medium.com/@caulfieldOwen/youre-missing-out-on-a-better-mac-terminal-experience-d73647abf6d7>`_
* `MacOS Terminal and Shell Setup with configuration files <https://vict0rs.ch/2018/01/30/mac-terminal-shell-power-user>`_
* `My Terminal Setup: iTerm + Zsh <https://zen-of-programming.com/terminal-setup/>`_
* `zsh <https://sourabhbajaj.com/mac-setup/iTerm/zsh.html>`_
* `Become A Command-Line Power User With Oh-My-ZSH And Z <https://www.smashingmagazine.com/2015/07/become-command-line-power-user-oh-my-zsh-z/>`_
* `Faster and enjoyable ZSH (maybe) <https://htr3n.github.io/2018/07/faster-zsh/>`_

