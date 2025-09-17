pkgname=mpg123
pkgver=1.33.2
pkgrel=1
pkgdesc="Console based real time MPEG Audio Player for Layer 1, 2 and 3"
arch=('x86_64')
url="https://mpg123.de"
license=('LGPL-2.1-only')
depends=('alsa-lib')
source=(https://downloads.sourceforge.net/mpg123/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(2c54fabbfa696dce8f9b137c8ef7a429a061f8fe633cd7d0a511809855f2c219)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-int-quality
        --with-default-audio=alsa
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
