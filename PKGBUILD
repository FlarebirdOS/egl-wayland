pkgname=egl-wayland
pkgver=1.1.20
pkgrel=1
pkgdesc="EGLStream-based Wayland external platform"
arch=('x86_64')
url="https://github.com/NVIDIA/egl-wayland"
license=('MIT')
depends=(
    'eglexternalplatform'
    'glibc'
    'libdrm'
    'wayland'
)
makedepends=(
    'git'
    'libglvnd>=1.3.4'
    'meson'
    'wayland-protocols'
)
source=(git+ssh://git@github.com/NVIDIA/egl-wayland#tag=${pkgver})
sha256sums=(cb67369a5ed94c4390191e20f5c2bd9e7372d9a893903125fab59f86ad290564)

build() {
    cd ${pkgname}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
