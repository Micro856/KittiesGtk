system = host_machine.system()

kittiesgtk_sources = [
  'main.vala',
  'application.vala',
  'window.vala',
  'backend.vala',
  'gary_api.vala',
  'rory_api.vala',
  'arrays.vala',
]

if system == 'darwin' or system == 'android'
  kittiesgtk_sources += 'pixbuf-render.vala'
else
  kittiesgtk_sources += 'glycin-render.vala'
endif

kittiesgtk_deps = [
  config_dep,
  dependency('gtk4'),
  dependency('libadwaita-1', version: '>= 1.4'),
  dependency('libsoup-3.0'),
  dependency('json-glib-1.0'),
  dependency('gio-2.0'),
]

if system == 'darwin' or system == 'android'
  kittiesgtk_deps += dependency('gdk-pixbuf-2.0')
else
  kittiesgtk_deps += dependency('glycin-2')
  kittiesgtk_deps += dependency('glycin-gtk4-2')
endif

blueprints = custom_target('blueprints',
  input: files(
    'window.blp',
    'shortcuts-dialog.blp',
  ),
  output: '.',
  command: [find_program('blueprint-compiler'), 'batch-compile', '--minify', '@OUTPUT@', '@CURRENT_SOURCE_DIR@', '@INPUT@'],
)

kittiesgtk_sources += gnome.compile_resources('kittiesgtk-resources',
  'kittiesgtk.gresource.xml',
  c_name: 'kittiesgtk',
  dependencies: [blueprints],
)

executable('kittiesgtk', kittiesgtk_sources,
  dependencies: kittiesgtk_deps,
  include_directories: config_inc,
       install: true,
)
