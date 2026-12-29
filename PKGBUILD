# Maintainer: Vikyek <https://github.com/Vikyek>
pkgname=caelestia-hybrid-git
pkgver=r3336.gd2ee107
pkgrel=1
pkgdesc="One Quickshell desktop shell merging MiDnight Shell and OP-Caelestia on top of upstream Caelestia"
arch=('x86_64')
url="https://github.com/Vikyek/caelestia-hybrid"
license=('GPL-3.0-or-later')
depends=(
    'quickshell-git'
    'midnight-cli-git'
    'qt6-base'
    'qt6-declarative'
    'libqalculate'
    'libpipewire'
    'aubio'
    'libcava'
    'protobuf'
    'openssl'
    'networkmanager'
    'lm_sensors'
    'brightnessctl'
    'ddcutil'
    'app2unit'
    'power-profiles-daemon'
    'ttf-material-symbols-variable'
    'ttf-rubik-vf'
    'ttf-cascadia-code-nerd'
)
optdepends=(
    'pacman-contrib: check for official Arch repository updates in Nexus'
    'flatpak: check for Flatpak updates in Nexus'
)
makedepends=(
    'git'
    'cmake'
    'ninja'
    'qt6-shadertools'
)
provides=('caelestia-hybrid')
conflicts=('caelestia-hybrid')
source=("$pkgname::git+$url.git")
install="$pkgname.install"
sha256sums=('SKIP')

pkgver() {
    cd "$pkgname"
    printf "r%s.g%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

build() {
    cd "$pkgname"
    cmake -B build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DVERSION="0.1.0" \
        -DGIT_REVISION="unknown"
    cmake --build build
}

package() {
    cd "$pkgname"
    DESTDIR="$pkgdir" cmake --install build

    # Install documentation and license
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
