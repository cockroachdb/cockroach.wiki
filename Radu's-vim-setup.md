A quick and dirty for how to get started with `vim` and `go`.

### 1. Install [pathogen](https://github.com/tpope/vim-pathogen)
```
mkdir -p ~/.vim/autoload ~/.vim/bundle && \
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```
And add to the top of `~/.vimrc`:
```vim
execute pathogen#infect()
syntax on
filetype plugin indent on
```

### 2. Install [vim-go](https://github.com/fatih/vim-go)

```
git clone https://github.com/fatih/vim-go.git ~/.vim/bundle/vim-go
```
Add these to `~/.vimrc`:
```vim
let g:go_highlight_functions = 1
let g:go_highlight_methods = 1
let g:go_highlight_structs = 1
let g:go_highlight_build_constraints = 1
autocmd FileType go set number fo+=croq tw=100
autocmd Filetype go set makeprg=go\ build\ .
autocmd Filetype go nmap <C-]> :exec("GoDef")<CR>
autocmd Filetype go nmap <F9> :GoReferrers<CR>
autocmd Filetype go nmap <C-\> <Plug>(go-def-split)
autocmd Filetype go nmap <Space> <Plug>(go-info)
```
Make sure `$GOPATH` is set correctly, start `vim` and run
```
:GoInstallBinaries
```

### Optional: set up [ag](https://github.com/rking/ag.vim)

Install `ag` (a faster, better `grep`) on your system. On Debian:
```
apt-get install silversearcher-ag
```
Then install the vim plugin
```
cd ~/.vim/bundle && git clone https://github.com/rking/ag.vim
```