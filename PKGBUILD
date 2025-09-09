pkgname=xorg-xsetroot
pkgver=1.1.3
pkgrel=1
pkgdesc="Classic X utility to set your root window background to a given pattern or color"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT-open-group')
groups=('xorg-apps' 'xorg')
depends=(
    'libx11'
    'libxcursor'
    'libxmu'
)
makedepends=(
    'xbitmaps'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(6081b45a9eb4426e045d259d1e144b32417fb635e5b96aa90647365ac96638d1)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
