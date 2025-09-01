pkgname=tar
pkgver=1.35
pkgrel=2
pkgdesc="Utility used to store, backup, and transport files"
arch=('x86_64')
url="https://www.gnu.org/software/tar/"
license=('GPL-3.0-or-later')
groups=('base')
depends=(
    'acl'
    'glibc'
)
options=('!emptydirs')
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(4d62ff37342ec7aed748535323930c7cf94acf71c3591882b26a7ea50f3edc16)

build() {
    cd ${pkgname}-${pkgver}


    local configure_args=(
        --enable-backup-scripts
        ${configure_options}
    )

    FORCE_UNSAFE_CONFIGURE=1 ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    make -C doc install-html docdir=${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
