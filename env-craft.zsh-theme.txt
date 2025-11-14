zmodload zsh/datetime

__ENVCRAFT_START_TIME=0
__ENVCRAFT_UPDATE_INTERVAL=1
LAST_EXIT_CODE=0

function _envcraft_git_prompt() {
    local mode="$1"
    local git_main_color="%{$fg[yellow]%}"
    local git_aux_color="%{$fg[white]%}"
    local git_error_color="%{$fg_bold[red]%}"

    if [ -d .git ] || git rev-parse --git-dir > /dev/null 2>&1; then
        local branch_name current_hash tracking_remote tracking_branch remote_name branch_or_hash git_info git_status dirty_status
        branch_name=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
        current_hash=$(git rev-parse --short=7 HEAD 2>/dev/null)
        tracking_remote=$(git config --get branch."$branch_name".remote 2>/dev/null)
        tracking_branch=$(git config --get branch."$branch_name".merge 2>/dev/null | sed 's|^refs/heads/||')

        [[ -n "$tracking_remote" && "$tracking_remote" != "origin" ]] && remote_name="${git_aux_color}[${tracking_remote}]%{$reset_color%}"

        if [ "$branch_name" = "HEAD" ]; then
            branch_or_hash="${git_main_color}#${current_hash}%f"
        elif [[ "$mode" != "tiny" ]]; then
            branch_or_hash="${git_main_color}${branch_name}%f${remote_name}"
        fi

        if [[ -n "$branch_or_hash" ]]; then
            git_info="${git_main_color} ${branch_or_hash}%{$reset_color%}"
        else
            git_info="${git_main_color} %{$reset_color%}"
        fi

        git_status=$(git status --porcelain 2>/dev/null)
        dirty_status=""

        if [[ "$mode" != "tiny" && "$mode" != "narrow" ]]; then
            [[ -d .git/rebase-merge || -d .git/rebase-apply || -f .git/MERGE_HEAD || -f .git/CHERRY_PICK_HEAD || -f .git/REVERT_HEAD ]] \
                && dirty_status+=" %{$fg_bold[red]%}💥%{$reset_color%}"
            echo "$git_status" | grep -q '??' && dirty_status+="%{$fg[red]%} ?%{$reset_color%}"
            echo "$git_status" | grep -q '^.M' && dirty_status+="%{$fg[yellow]%} ✎%{$reset_color%}"
            echo "$git_status" | grep -q '^A' && dirty_status+="%{$fg[green]%} +%{$reset_color%}"

            local stash_count
            stash_count=$(git rev-list --walk-reflogs --ignore-missing --count refs/stash 2>/dev/null || echo 0)
            stash_count=$(echo "$stash_count" | tr -d ' ')
            (( stash_count > 0 )) && dirty_status+=" %{$fg[magenta]%}${stash_count} %{$reset_color%}"
        fi

        local tracking_status_core="" is_tracked=false
        if [[ -n "$tracking_remote" && -n "$tracking_branch" ]]; then
            local remote_ref="${tracking_remote}/${tracking_branch}"
            local upstream_info
            upstream_info=$(git rev-list --left-right --count HEAD..."$remote_ref" 2>/dev/null)
            is_tracked=true
            if [[ -n "$upstream_info" ]]; then
                local ahead behind
                ahead=$(echo "$upstream_info" | cut -f 1)
                behind=$(echo "$upstream_info" | cut -f 2)
                (( ahead > 0 )) && tracking_status_core+="%{$fg_bold[green]%}↑${ahead}%{$reset_color%}"
                (( behind > 0 )) && tracking_status_core+="%{$fg_bold[red]%}↓${behind}%{$reset_color%}"
                (( ahead == 0 && behind == 0 )) && tracking_status_core+="%{$fg_bold[green]%}✓%{$reset_color%}"
            fi
        fi

        local tracking_status=""
        if [[ -n "$tracking_status_core" ]]; then
            tracking_status+=" ${git_aux_color}[${tracking_status_core}${git_aux_color}]%{$reset_color%}"
        elif [[ "$is_tracked" = true ]]; then
            tracking_status+=" ${git_aux_color}[%{$fg_bold[green]%}✓%{$reset_color%}${git_aux_color}]%{$reset_color%}"
        fi

        if [[ "$mode" == "wide" && "$branch_name" != "HEAD" ]]; then
            git_info+="${git_aux_color}(%{$reset_color%}${git_main_color}%b${current_hash}%b%{$reset_color%}${git_aux_color})%{$reset_color%}"
        fi

        echo "${git_info}${dirty_status}${tracking_status}"
    fi
}

function _envcraft_status_prefix() {
    local screen_mode="$1"
    local aux_color="%{$fg[white]%}"
    local status_prefix=""
    local prompt_icon="" env_name="" python_version="" node_version="" tf_workspace docker_context docker_segment

    if [[ -n "$CONDA_DEFAULT_ENV" ]]; then
        prompt_icon=""
        env_name="$CONDA_DEFAULT_ENV"
    elif [[ -n "$VIRTUAL_ENV" ]]; then
        prompt_icon=""
        env_name=$(basename "$VIRTUAL_ENV")
        python_version=$(python --version 2>&1 | awk '{print $2}')
    fi

    if [[ -n "$env_name" ]]; then
        if [[ "$screen_mode" == "tiny" ]]; then
            status_prefix+="%{$fg_bold[blue]%}${prompt_icon}%{$reset_color%} "
        else
            status_prefix+="%{$fg_bold[blue]%}${prompt_icon}%{$reset_color%} %{$aux_color%}[%{$reset_color%}%{$fg[yellow]%}v${python_version} - ${env_name}%{$aux_color%}]%{$reset_color%} "
        fi
    fi

    if [[ -n $(find . -maxdepth 1 -type f -name "*.tf" 2>/dev/null) ]] && command -v terraform >/dev/null 2>&1; then
        tf_workspace=$(terraform workspace show 2>/dev/null)
        [[ $? -eq 0 && -n "$tf_workspace" ]] && status_prefix+="%{$fg[magenta]%}%{$reset_color%} %{$aux_color%}[%{$fg[magenta]%}${tf_workspace}%{$aux_color%}]%{$reset_color%} "
    fi

    if [[ "$screen_mode" == "normal" || "$screen_mode" == "wide" ]]; then
        if [[ -n "$DOCKER_HOST" || -n "$DOCKER_CONTEXT" ]]; then
            docker_context="${DOCKER_CONTEXT:-default}"
            docker_segment="%{$fg_bold[blue]%} %{$aux_color%}[%{$reset_color%}%{$fg[cyan]%}%b${docker_context}%b%{$reset_color%}%{$aux_color%}]%{$reset_color%} "
            status_prefix+="${docker_segment}"
        fi
    fi

    echo "$status_prefix"
}

function _envcraft_user_host_segment() {
    local screen_mode="$1"
    local user_icon=""
    local user_color="%{$fg[green]%}"
    local home_icon_color="%{$fg[magenta]%}"
    local special_dir_icon_color="%{$fg[yellow]%}"
    local custom_icon="" custom_color=""

    if [[ $EUID == 0 ]]; then
        user_color="%{$fg_bold[red]%}"
        user_icon=""
    else
        case "$PWD" in
            "$HOME") custom_icon=""; custom_color="$home_icon_color";;
            "$HOME"/Documents*) custom_icon=""; custom_color="$special_dir_icon_color";;
            "$HOME"/Downloads*) custom_icon=""; custom_color="$special_dir_icon_color";;
            "$HOME"/Music*) custom_icon=""; custom_color="$special_dir_icon_color";;
            "$HOME"/Videos*) custom_icon=""; custom_color="$special_dir_icon_color";;
            "$HOME"/Pictures*|"$HOME"/Images*) custom_icon=""; custom_color="$special_dir_icon_color";;
            "$HOME"/Desktop*) custom_icon=""; custom_color="$special_dir_icon_color";;
        esac
    fi

    local icon_to_use="${custom_icon:-$user_icon}"
    local color_to_use="${custom_color:-$user_color}"

    if [[ "$screen_mode" == "wide" ]]; then
        echo "${color_to_use}${icon_to_use} %n%{$reset_color%}%{$fg[white]%}@%m%{$reset_color%} "
    elif [[ "$screen_mode" == "normal" || "$screen_mode" == "narrow" || -n "$SSH_TTY" ]]; then
        echo "${color_to_use}${icon_to_use} %n%{$reset_color%} "
    fi
}

function _envcraft_readonly_prefix() {
    [[ ! -w "$PWD" ]] && echo "%{$fg_bold[red]%}%{$reset_color%} "
}

function _envcraft_current_path() {
    local path_color="%{$fg[cyan]%}" folder_icon_open="" folder_icon_closed=""
    local max_path_length=$(( COLUMNS - 15 ))
    if (( max_path_length < 5 )); then
        echo "%{$path_color%}${folder_icon_closed} %3c%{$reset_color%}"
    elif (( max_path_length < 20 )); then
        echo "%{$path_color%}${folder_icon_closed} %c%{$reset_color%}"
    else
        echo "%{$path_color%}${folder_icon_open} %~%{$reset_color%}"
    fi
}

function _envcraft_project_indicator() {
    local indicator_icon indicator_color project_indicator=""

    if [[ -f "TODO.md" ]] || [[ -d "FIXME" ]] || [[ -n $(find . -maxdepth 1 -type f -name "BUG" 2>/dev/null) ]]; then
        indicator_icon=""
        indicator_color="%{$fg_bold[yellow]%}"
        project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.env*" -o -name ".htpasswd" -o -name "secrets.yaml" -o -name "*.key" 2>/dev/null) ]]; then
        if [[ -n $(git status --porcelain 2>/dev/null | grep -E '(\.env|\.htpasswd|secrets\.yaml|\.key)') ]]; then
            indicator_icon=""
            indicator_color="%{$fg_bold[red]%}"
            project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
        fi
    fi

    if [[ -n $(find . -maxdepth 1 -type f -name "*.csproj" -o -name "*.sln" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg_bold[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.h" -o -name "*.cpp" -o -name "*.c" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Cargo.toml" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "build.gradle.kts" ]] || [[ -n $(find . -maxdepth 1 -type f -name "*.kt" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "pom.xml" ]] || [[ -f "build.gradle" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "composer.json" ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "deno.json" ]] || [[ -f "deps.ts" ]]; then
        indicator_icon=""; indicator_color="%{$fg[cyan]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "mix.exs" ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "stack.yaml" ]] || [[ -f "cabal.project" ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "project.clj" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Rakefile" ]] || [[ -d "config/initializers" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "pubspec.yaml" ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "tsconfig.json" ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f ".gitmodules" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.pl" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Package.swift" ]] || [[ -n $(find . -maxdepth 1 -type f -name "*.swift" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.lua" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.ps1" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "shell.nix" ]] || [[ -f "flake.nix" ]]; then
        indicator_icon=""; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.sql" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[cyan]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi

    if [[ -f "requirements.txt" ]] || [[ -f "setup.py" ]] || [[ -f "pyproject.toml" ]] || [[ -n $(find . -maxdepth 1 -type f -name "*.py" 2>/dev/null) ]]; then
        local pyver=$(python --version 2>&1 | awk '{print $2}')
        if ! [[ -n "$pyver"  ]] ||  [[ -n "$VIRTUAL_ENV" ]]; then
            project_indicator+="%{$fg_bold[blue]%} %{$reset_color%} "
        elif [[ -n "$pyver"  ]] && ! [[ -n "$VIRTUAL_ENV" ]]; then
            project_indicator+="%{$fg_bold[blue]%} %{$aux_color%}[%{$reset_color%}%{$fg[yellow]%}v${pyver}%{$aux_color%}]%{$reset_color%} "
        fi
    fi

    if [[ -f "package.json" ]] && [[ -n $(find . -maxdepth 1 -type f -name "*.js" 2>/dev/null) ]]; then
        local nodever=$(node -v 2>/dev/null | sed 's/v//')
        if [[ -n "$nodever" ]]; then
            project_indicator+="%{$fg_bold[green]%}%{$aux_color%}[%{$reset_color%}%{$fg[white]%}v${nodever}%{$aux_color%}]%{$reset_color%} "
        fi
    fi

    if [[ -f "go.mod" ]] || [[ -f "go.sum" ]]; then
        local gover=$(go version 2>/dev/null | awk '{print $3}' | sed 's/go//')
        if [[ -n "$gover" ]]; then
            project_indicator+="%{$fg_bold[cyan]%}${gover}%{$reset_color%} "
        fi
    fi

    if [[ -f "Gemfile" ]]; then
        local rubyver=$(ruby -v 2>/dev/null | awk '{print $2}')
        if [[ -n "$rubyver" ]]; then
            project_indicator+="%{$fg_bold[red]%}${rubyver}%{$reset_color%} "
        fi
    fi

    if [[ -f ".project" ]]; then
        project_indicator+="%{$fg_bold[yellow]%} Project%{$reset_color%} "
    fi
    if [[ -f ".workspace" ]]; then
        project_indicator+="%{$fg_bold[magenta]%} Workspace%{$reset_color%} "
    fi

    if [[ -f "Dockerfile" ]] || [[ -f "docker-compose.yml" ]]; then
        indicator_icon=""; indicator_color="%{$fg_bold[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
        if command docker ps -q 2>/dev/null | grep -q .; then
            local run_icon=""; local run_color="%{$fg_bold[green]%}"; project_indicator+="${run_color}${run_icon}%{$reset_color%} "
        fi
    fi
    if [[ -d "k8s" ]] || [[ -d "deployments" ]]; then
        indicator_icon="☸"; indicator_color="%{$fg[cyan]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Chart.yaml" ]]; then
        indicator_icon="⎈"; indicator_color="%{$fg[blue]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Vagrantfile" ]]; then
        indicator_icon=""; indicator_color="%{$fg[green]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "ansible.cfg" ]] || [[ -d "playbooks" ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.tf" 2>/dev/null) ]] || [[ -f "serverless.yml" ]]; then
        indicator_icon=""; indicator_color="%{$fg[green]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi

    if [[ -d ".github/workflows" ]]; then
        indicator_icon=""
        indicator_color="%{$fg_bold[white]%}"
    elif [[ -f ".gitlab-ci.yml" ]]; then
        indicator_icon=""
        indicator_color="%{$fg_bold[yellow]%}"
    elif [[ -f ".travis.yml" ]]; then
        indicator_icon=""
        indicator_color="%{$fg_bold[blue]%}"
    fi
    project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "

    if [[ -f "database.yml" ]] || [[ -d "migrations" ]] || [[ -d "sql" ]]; then
        indicator_icon=""; indicator_color="%{$fg[green]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "jest.config.js" ]] || [[ -d "tests" ]] || [[ -f "pytest.ini" ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "webpack.config.js" ]] || [[ -f "vite.config.js" ]]; then
        indicator_icon=""; indicator_color="%{$fg_bold[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Gemfile" ]] || [[ -f ".npmrc" ]]; then
        indicator_icon=""; indicator_color="%{$fg[white]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f ".env" ]]; then
        indicator_icon=""; indicator_color="%{$fg[cyan]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.log" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi

    if [[ -f "LICENSE" ]] || [[ -f "LICENSE.md" ]] || [[ -f "LICENCE.txt" ]]; then
        indicator_icon=""; indicator_color="%{$fg[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "PATENTS" ]] || [[ -f "AUTHORS" ]]; then
        indicator_icon=""; indicator_color="%{$fg[green]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "README.md" ]] || [[ -f "README.txt" ]] || [[ -f "INSTALL" ]] || [[ -f "SETUP.md" ]]; then
        indicator_icon=""; indicator_color="%{$fg[white]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "CONTRIBUTING.md" ]] || [[ -f "CODE_OF_CONDUCT.md" ]]; then
        indicator_icon=""; indicator_color="%{$fg[white]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.adoc" -o -name "*.asc" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "conf.py" ]] || [[ -f "index.rst" ]]; then
        indicator_icon=""; indicator_color="%{$fg[magenta]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi

    local generic_yaml_files=$(find . -maxdepth 1 -type f \( -name "*.yaml" -o -name "*.yml" \) 2>/dev/null)
    if [[ -n "$generic_yaml_files" ]]; then
        local excluded_yaml="docker-compose.yml .gitlab-ci.yml .travis.yml serverless.yml pubspec.yaml"
        local found_generic_yaml=false
        for file in $generic_yaml_files; do
            local base_file=$(basename "$file")
            if ! [[ " $excluded_yaml " =~ " ${base_file} " ]]; then
                found_generic_yaml=true
                break
            fi
        done
        if [[ "$found_generic_yaml" = true ]]; then
            indicator_icon=""; indicator_color="%{$fg[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
        fi
    fi
    if [[ -n $(find . -maxdepth 1 -type f -name "*.json" 2>/dev/null) ]]; then
        local excluded_json="package.json tsconfig.json composer.json deno.json"
        local found_generic_json=false
        for file in $(find . -maxdepth 1 -type f -name "*.json" 2>/dev/null); do
            local base_file=$(basename "$file")
            if ! [[ " $excluded_json " =~ " ${base_file} " ]]; then
                found_generic_json=true
                break
            fi
        done
        if [[ "$found_generic_json" = true ]]; then
            indicator_icon=""; indicator_color="%{$fg[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
        fi
    fi

    if [[ -d "scripts" ]] || [[ -n $(find . -maxdepth 1 -type f -name "*.sh" 2>/dev/null) ]]; then
        indicator_icon=""; indicator_color="%{$fg[green]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -d "dist" ]] || [[ -d "build" ]]; then
        indicator_icon=""; indicator_color="%{$fg[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -d "assets" ]] || [[ -d "static" ]] || [[ -d "images" ]]; then
        indicator_icon=""; indicator_color="%{$fg[yellow]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "CMakeLists.txt" ]]; then
        indicator_icon=""; indicator_color="%{$fg[white]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -f "Makefile" ]] || [[ -f "makefile" ]] || [[ -f "GNUmakefile" ]]; then
        indicator_icon=""; indicator_color="%{$fg_bold[red]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi
    if [[ -d ".config" ]] || [[ -d ".local" ]]; then
        indicator_icon=""; indicator_color="%{$fg[white]%}"; project_indicator+="${indicator_color}${indicator_icon}%{$reset_color%} "
    fi

    if [[ -n "$project_indicator" ]]; then
        project_indicator="${project_indicator:0:-1}"
        project_indicator=" ${project_indicator}"
    fi
    echo "$project_indicator"
}

function _envcraft_jobs_segment() {
    local jobs_count job_icon jobs_string
    jobs_count=$(jobs -p 2>/dev/null | wc -l | tr -d ' ')
    if (( jobs_count > 0 )); then
        job_icon=""
        jobs_string="%{$fg_bold[cyan]%}${job_icon} ${jobs_count}%{$reset_color%} "
    fi
    echo "$jobs_string"
}

function _envcraft_preexec() {
    if [[ -n "$1" && ! "$1" =~ (zle|history|prompt|zsh_periodic) ]]; then
        __ENVCRAFT_START_TIME=$SECONDS
        if functions zsh_periodic_enable; then
            ! zsh_periodic_enabled && zsh_periodic $__ENVCRAFT_UPDATE_INTERVAL
            zsh_periodic_enable
        fi
    fi
}

function _envcraft_precmd() {
    LAST_EXIT_CODE=$?
    if (( __ENVCRAFT_START_TIME > 0 )); then
        LAST_COMMAND_SECONDS=$(( SECONDS - __ENVCRAFT_START_TIME ))
        __ENVCRAFT_START_TIME=0
        if functions zsh_periodic_disable; then
            zsh_periodic_disable
        fi
    fi
    envcraft_prompt
}

function _envcraft_periodic() {
    (( __ENVCRAFT_START_TIME > 0 )) && zle reset-prompt
}

function envcraft_prompt() {
    local screen_mode=""
    local fs_type=""
    local fs_icon=""
    local fs_name=""
    local -a match
    local root_device=$(df -P / 2>/dev/null | awk 'NR>1 {print $1}')
    local current_device=$(df -P "$PWD" 2>/dev/null | awk 'NR>1 {print $1}')
    if (( COLUMNS < 40 )); then
        screen_mode="tiny"
    elif (( COLUMNS < 60 )); then
        screen_mode="narrow"
    elif (( COLUMNS < 100 )); then
        screen_mode="normal"
    else
        screen_mode="wide"
    fi

    local aux_color="%{$fg[white]%}"

    local timer="" timer_icon="" command_seconds=0
    if (( __ENVCRAFT_START_TIME > 0 )); then
        command_seconds=$(( SECONDS - __ENVCRAFT_START_TIME ))
        timer=" ${aux_color}${timer_icon} (%{$reset_color%}%{$fg_bold[yellow]%}${command_seconds}s%{$reset_color%}%{$aux_color%})%{$reset_color%}"
    elif [[ -n "$LAST_COMMAND_SECONDS" && LAST_COMMAND_SECONDS > 0 ]]; then
        command_seconds=$LAST_COMMAND_SECONDS
        (( command_seconds > 0 )) && timer=" ${aux_color}${timer_icon} (%{$reset_color%}%{$fg[cyan]%}${command_seconds}s%{$reset_color%}%{$aux_color%})%{$reset_color%}"
        unset LAST_COMMAND_SECONDS
    fi
    local exit_code_symbol=""
    (( LAST_EXIT_CODE != 0 )) && exit_code_symbol="%{$fg_bold[red]%}✘%{$reset_color%} " || exit_code_symbol="%{$fg_bold[green]%}✔%{$reset_color%} "

    local date_time_formatted
    if [[ "$screen_mode" == "tiny" || "$screen_mode" == "narrow" ]]; then
        date_time_formatted="%{$aux_color%}(%{$reset_color%}%{$fg[cyan]%}%T%{$reset_color%}%{$aux_color%})%{$reset_color%}"
    else
        date_time_formatted="%{$aux_color%}[%{$reset_color%}%{$fg[cyan]%}%D{%Y-%m-%d} %T%{$reset_color%}%{$aux_color%}]%{$reset_color%}"
    fi
    RPROMPT="${exit_code_symbol}${date_time_formatted}${timer}"

    local status_prefix user_host_segment readonly_prefix current_path git_segment project_indicator jobs_string
    status_prefix=$(_envcraft_status_prefix "$screen_mode")
    user_host_segment=$(_envcraft_user_host_segment "$screen_mode")
    readonly_prefix=$(_envcraft_readonly_prefix)
    current_path=$(_envcraft_current_path)
    git_segment="\$(_envcraft_git_prompt $screen_mode)"
    project_indicator=$(_envcraft_project_indicator)
    jobs_string=$(_envcraft_jobs_segment)

    local prompt_symbol="%{$fg_bold[white]%}❯%{$reset_color%}"
    local status_str="${status_prefix}${user_host_segment}${readonly_prefix}${current_path} ${git_segment}${project_indicator} ${prompt_symbol} "

    if [[ -n "$jobs_string" ]]; then
        PS1="${jobs_string}${status_str}"
    else
        PS1="${status_str}"
    fi
}

preexec_functions+=(_envcraft_preexec)
precmd_functions+=(_envcraft_precmd)
zsh_periodic_functions+=(_envcraft_periodic)
