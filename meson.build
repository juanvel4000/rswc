project(
  'rswc',
  'c',
  version: files('VERSION'),
  default_options: [
    'warning_level=3',
    'c_std=c89',
    'werror=false',
  ],
  license: 'BSD-3-Clause',
  license_files: ['LICENSE', 'THIRD-PARTY-LICENSES'],
  meson_version: '>=1.1',
)

add_project_arguments('-D_XOPEN_SOURCE=700', language: 'c')
add_project_arguments('-D_DEFAULT_SOURCE', language: 'c')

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
