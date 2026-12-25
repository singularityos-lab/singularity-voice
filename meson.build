project('singularity-voice', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-voice"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  add_project_arguments('-DVOICE_SYSCONFDIR="@0@"'.format(get_option('prefix') / get_option('sysconfdir')), language: 'c')

  gtk_dep = dependency('sit-1')
  gee_dep = dependency('gee-0.8')
  json_dep = dependency('json-glib-1.0')
  gst_dep = dependency('gstreamer-1.0')
  gst_app_dep = dependency('gstreamer-app-1.0')
  m_dep = meson.get_compiler('c').find_library('m', required: false)

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  executable('singularity-voice',
    files(
      'legacy/src/model.vala',
      'legacy/src/formats.vala',
      'legacy/src/audio.vala',
      'legacy/src/library.vala',
      'legacy/src/transcriber.vala',
      'legacy/src/waveform_view.vala',
      'legacy/src/device_picker.vala',
      'legacy/src/recording_list.vala',
      'legacy/src/window.vala',
      'legacy/src/app.vala',
      'legacy/src/agent_intents.vala',
      'legacy/src/gate.c',
    ),
    vala_args: ['--vapidir=' + meson.current_source_dir() / 'legacy' / 'vapi', '--pkg=voicegate'],
    include_directories: include_directories('legacy/src'),
    dependencies: [gtk_dep, gee_dep, json_dep, gst_dep, gst_app_dep, libsingularity_dep, m_dep],
    install: true
  )

  model_test = executable('voice-model-test',
    files('legacy/src/model.vala', 'legacy/tests/model_test.vala'),
    dependencies: [dependency('gio-2.0'), m_dep],
  )
  test('voice-model', model_test)
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-voice', check: true)
  custom_target('singularity-voice',
    output: 'singularity-voice',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-voice',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-voice',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.voice.service.in',
  output: 'dev.sinty.voice.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.voice.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.voice.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.voice.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.voice.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.voice.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
