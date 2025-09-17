pkgname=accountsservice
pkgver=23.13.9
pkgrel=1
pkgdesc="D-Bus interface for user account query and manipulation"
arch=('x86_64')
url="https://www.freedesktop.org/wiki/Software/AccountsService"
license=('GPL-3.0-or-later')
depends=(
    'gcc-libs'
    'glib2'
    'glibc'
    'libxcrypt'
    'polkit'
    'shadow'
    'systemd'
)
makedepends=(
    'docbook-xsl'
    'glib2-devel'
    'gtk-doc'
    'meson'
    'vala'
    'xmlto'
)
source=(https://www.freedesktop.org/software/accountsservice/${pkgname}-${pkgver}.tar.xz
    https://gitlab.freedesktop.org/accountsservice/accountsservice/-/commit/da65bee12d9118fe1a49c8718d428fe61d232339.patch
    https://gitlab.freedesktop.org/accountsservice/accountsservice/-/commit/ad0365b77b583da06bcd1e8da4c1bed74129895a.patch
    0001-tests-Drop-check-format-test.patch
    accounts-daemon-restart.hook)
sha256sums=(adda4cdeae24fa0992e7df3ffff9effa7090be3ac233a3edfdf69d5a9c9b924f
    c2ffa81d43c59a0bd0b7b1b2de2335e41ead845cfb725cb00cd89c239d9d359b
    2a5a5e6023e908413132fc2f7b0b3bfb64b8f2124d9ee6dac6dc427441cc5925
    522e41796169fb9fd843a848e307cd7a2bd536adef487cec0f9b6ba2905e8b13
    28f1e803eff72253bcae7afe5963b1bee75c468231213555971549d95eef996c)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/da65bee12d9118fe1a49c8718d428fe61d232339.patch
    patch -Np1 -i ${srcdir}/ad0365b77b583da06bcd1e8da4c1bed74129895a.patch
    patch -Np1 -i ${srcdir}/0001-tests-Drop-check-format-test.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D admin_group=wheel
        -D introspection=false
        -D docbook=true
        -D gtk_doc=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    install -Dt ${pkgdir}/usr/share/libalpm/hooks -m644 ${srcdir}/*.hook
    install -d ${pkgdir}/usr/share/accountsservice/interfaces
}
