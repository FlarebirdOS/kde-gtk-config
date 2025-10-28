pkgname=kde-gtk-config
pkgver=6.5.0
pkgrel=1
pkgdesc="Syncs KDE settings to GTK applications"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'bash'
    'gcc-libs'
    'glib2'
    'glibc'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'kdecoration'
    'kguiaddons'
    'kwindowsystem'
    'qt6-qtbase'
    'qt6-qtsvg'
    'xsettingsd'
    'xdg-desktop-portal-gtk'
    'xsettingsd'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'gtk3'
    'sassc'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(edf758bac07737dfe5dfde0b797b8646a8669c8369f0f9d4a2ba1a02fe462e0e)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
