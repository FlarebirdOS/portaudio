pkgname=portaudio
pkgver=19.7.0
pkgrel=1
pkgdesc="A free, cross-platform, open source, audio I/O library."
arch=('x86_64')
url="https://github.com/portaudio/portaudio/"
license=('MIT')
depends=(
    'alsa-lib'
    'gcc-libs'
    'glibc'
    'pipewire-jack'
)
makedepends=(
    'cmake'
)
source=(https://github.com/portaudio/portaudio/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(5af29ba58bbdbb7bbcefaaecc77ec8fc413f0db6f4c4e286c40c3e1b83174fa0)

prepare() {
    cd ${pkgname}-${pkgver}

    (
        cd bindings/cpp

        autoreconf -fiv
    )

    autoreconf -fiv

}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-cxx
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    # build breaks with multiple jobs when building C++ bindings:
    # https://github.com/PortAudio/portaudio/issues/540
    make -j1
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
