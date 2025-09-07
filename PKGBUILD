pkgname=libunwind
pkgver=1.8.3
pkgrel=1
pkgdesc="Determine and manipulate the call-chain of a program"
arch=('x86_64')
url="ttps://www.nongnu.org/libunwind"
license=('MIT')
depends=(
    'glibc'
    'zlib'
    'xz'
)
source=(https://github.com/libunwind/libunwind/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(be30d910e67f58d82e753231f1357f326a1a088acf126b21ff77e60aab19b90b)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i '/func.s/s/s//' tests/Gtest-nomalloc.c
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
