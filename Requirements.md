Laravel.vim depends on [composer.vim][vim-composer] and has an optional
dependency on [dispatch.vim][dispatch] for asynchronous execution of commands
and an optional dependency on [projectionist.vim][projectionist] for [navigation
commands](Navigation-Commands).

```vim
Plug 'tpope/vim-dispatch'         " optional
Plug 'tpope/vim-projectionist'    " optional
Plug 'noahfrederick/vim-composer'
Plug 'noahfrederick/vim-laravel'
```

[vim-composer]: https://github.com/noahfrederick/vim-composer
[projectionist]: https://github.com/tpope/vim-projectionist
[dispatch]: https://github.com/tpope/vim-dispatch