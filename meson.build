project(
  'rswc',
  'c',
  version: files('VERSION'),
  default_options: [
    'warning_level=3',
    'c_std=c89',
    'werror=false',
    'c_args=-Wall -Wextra',
  ],
  license: 'BSD-3-Clause',
  license_files: ['LICENSE', 'THIRD-PARTY-LICENSES'],
  meson_version: '>=1.1',
)

inc = include_directories('include')

subdir('libfetch')
subdir('src')
subdir('doc')

install_data(
  'LICENSE',
  'THIRD-PARTY-LICENSES',
  install_dir: get_option('datadir') / 'licenses' / 'rswc',
)

install_data(
  'README.md',
  'CHANGELOG.md',
  install_dir: get_option('datadir') / 'doc' / 'rswc',
)
