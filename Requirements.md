Laravel.vim has special integrations with several other plug-ins, and many optional features depend on them:

| Feature                                                           | Depends on...                                                       |
|-------------------------------------------------------------------|---------------------------------------------------------------------|
| Class namespace detection                                         | [composer.vim][vim-composer]                                        |
| Feature detection (for compatibility with older Laravel versions) | [composer.vim][vim-composer]                                        |
| Jump to class definition with `gf`                                | [composer.vim][vim-composer] and [projectionist.vim][projectionist] |
| The `:Console` and `:Start` commands                              | [dispatch.vim][dispatch] and [projectionist.vim][projectionist]     |
| [Navigation commands](Navigation-Commands)                        | [projectionist.vim][projectionist]                                  |
| `Artisan make:*` loads generated file into buffer                 | [projectionist.vim][projectionist]                                  |
| Insert-mode completion                                            | [nvim-completion-manager][ncm] or [NCM2][ncm2]†                     |

† Want to see another completion manager supported? [Help add support](https://github.com/noahfrederick/vim-laravel/issues/12).

## Installation with vim-plug

	Plug 'tpope/vim-dispatch'
	Plug 'tpope/vim-projectionist'
	Plug 'noahfrederick/vim-composer'
	Plug 'noahfrederick/vim-laravel'

[vim-composer]: https://github.com/noahfrederick/vim-composer
[projectionist]: https://github.com/tpope/vim-projectionist
[dispatch]: https://github.com/tpope/vim-dispatch
[ncm]: https://github.com/roxma/nvim-completion-manager
[ncm2]: https://github.com/ncm2/ncm2
