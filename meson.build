project(
    'cybutils',
    version: run_command(
        'sh',
        '-c', '''
        v=$(git describe --tags --always --dirty 2>/dev/null || true)
        v=${v#v}
        if [ -n "$v" ]; then
            if [ "${v%.*}" = "$v" ]; then
                v="0.0.0-$v"
            fi
            printf "%s" "$v"
        else
            echo "0.0.0"
        fi
        ''',
        check: false,
    ).stdout().strip(),
    license: 'AGPL-3.0-or-later',
)

prefix = get_option('prefix')
bindir = prefix / get_option('bindir')
datadir = prefix / get_option('datadir')
mandir = prefix / get_option('mandir')
pkgdatadir = datadir / meson.project_name()
pkgdocdir = datadir / 'doc' / meson.project_name()

project_author = 'Lenik'
project_email = 'cybutils@bodz.net'
project_year = 2026

conf_script = configuration_data()
conf_script.set('PKGDATADIR', pkgdatadir)

conf_man = configuration_data()
conf_man.set('PROJECT_VERSION', meson.project_version())
conf_man.set('PROJECT_AUTHOR', project_author)
conf_man.set('PROJECT_EMAIL', project_email)
conf_man.set('PROJECT_YEAR', project_year)

cyb_scripts = [
    'imgput',
    'imgupdate',
    'imgdel',
    'imgsearch',
    'ocr-languages',
    'ocr',
    'ocr-health',
    'ocr-health-ppocr',
    'ocr-ppocr',
    'speech2text',
    'speechdownload',
    'speechsynth',
    'txt2sql',
    'txt2sql-models',
    'txt2sql-heartbeat',
]

foreach s : cyb_scripts
    configure_file(
        input: 'scripts' / s,
        output: s,
        configuration: conf_script,
        install: true,
        install_dir: get_option('bindir'),
        install_mode: 'rwxr-xr-x',
    )
endforeach

install_data(
    'scripts/common',
    install_dir: pkgdatadir,
)

foreach s : cyb_scripts
    configure_file(
        input: 'man' / (s + '.1.in'),
        output: (s + '.1'),
        configuration: conf_man,
        install: true,
        install_dir: mandir / 'man1',
    )
endforeach

foreach s : cyb_scripts
    install_data(
        'completions' / s,
        install_dir: datadir / 'bash-completion' / 'completions',
    )
endforeach

install_data(
    [
        'LICENSE',
        'README.md',
        'README-zh.md',
    ],
    install_dir: pkgdocdir,
)

run_target(
    'look',
    command: [
        'bash',
        '-euc', '''
            tmpdir=$(mktemp -d)
            DESTDIR=$tmpdir meson install -C "@BUILD_ROOT@"
            tree "$tmpdir"
            rm -fr "$tmpdir"
        ''',
    ],
)

run_target(
    'install-symlinks',
    command: [
        'bash',
        '-euc', '''
            prefix="@0@"
            bindir="@1@"
            datadir="@2@"
            mandir="@3@"
            pkgdatadir="@4@"

            mkdir -p "$bindir" "$datadir/bash-completion/completions" \
                "$mandir/man1" "$pkgdatadir"

            for s in \
                imgput imgupdate imgdel imgsearch \
                ocr-languages ocr ocr-health ocr-health-ppocr ocr-ppocr \
                speech2text speechdownload speechsynth \
                txt2sql txt2sql-models txt2sql-heartbeat
            do
                sudo ln -sfn "@BUILD_ROOT@/$s" "$bindir/$s"
                sudo ln -sfn "@BUILD_ROOT@/$s.1" "$mandir/man1/$s.1"
                sudo ln -sfn "@SOURCE_ROOT@/completions/$s" \
                    "$datadir/bash-completion/completions/$s"
            done
            sudo ln -sfn "@SOURCE_ROOT@/scripts/common" "$pkgdatadir/common"

            printf "Symlinks installed under %s\n" "$prefix"
        '''.format(
            get_option('prefix'),
            bindir,
            datadir,
            mandir,
            pkgdatadir,
        ),
    ],
)

run_target(
    'uninstall-symlinks',
    command: [
        'bash',
        '-euc', '''
            bindir="@0@"
            datadir="@1@"
            mandir="@2@"
            pkgdatadir="@3@"

            for s in \
                imgput imgupdate imgdel imgsearch \
                ocr-languages ocr ocr-health ocr-health-ppocr ocr-ppocr \
                speech2text speechdownload speechsynth \
                txt2sql txt2sql-models txt2sql-heartbeat
            do
                for p in \
                    "$bindir/$s" \
                    "$mandir/man1/$s.1" \
                    "$datadir/bash-completion/completions/$s"
                do
                    if [ -L "$p" ]; then
                        sudo rm -f "$p"
                        printf "Removed %s\n" "$p"
                    fi
                done
            done
            if [ -L "$pkgdatadir/common" ]; then
                sudo rm -f "$pkgdatadir/common"
                printf "Removed %s\n" "$pkgdatadir/common"
            fi
        '''.format(
            bindir,
            datadir,
            mandir,
            pkgdatadir,
        ),
    ],
)
