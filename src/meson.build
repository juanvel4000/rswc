conf = configuration_data()

conf.set_quoted('RSWC_VERSION', meson.project_version())

configure_file(input: '../config.h.in', output: 'config.h', configuration: conf)

src = files('fetch.c', 'main.c')

executable(
  'rswc',
  src,
  dependencies: libfetch_dep,
  include_directories: inc,
  install: true,
)
