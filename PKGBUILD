pkgname=libdvdnav
pkgver=6.1.1
pkgrel=1
pkgdesc="Library to navigate DVD video disks"
arch=('x86_64')
url="https://www.videolan.org/developers/libdvdnav.html"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'libdvdread'
)
source=(https://get.videolan.org/libdvdnav/${pkgver}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(c191a7475947d323ff7680cf92c0fb1be8237701885f37656c64d04e98d18d48)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
