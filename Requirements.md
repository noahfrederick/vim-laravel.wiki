Laravel.vim has optional dependencies on [composer.vim][vim-composer],
[dispatch.vim][dispatch] (the `:Console` command),
[projectionist.vim][projectionist] ([navigation
commands](Navigation-Commands)), and
[nvim-completion-manager][ncm] (insert-mode completion):

	Plug 'tpope/vim-dispatch'             "| Optional
	Plug 'tpope/vim-projectionist'        "|
	Plug 'roxma/nvim-completion-manager'  "|
	Plug 'noahfrederick/vim-composer'     "|
	Plug 'noahfrederick/vim-laravel'

[vim-composer]: https://github.com/noahfrederick/vim-composer
[projectionist]: https://github.com/tpope/vim-projectionist
[dispatch]: https://github.com/tpope/vim-dispatch
[ncm]: https://github.com/roxma/nvim-completion-manager