# Modified from a version made by João Figueiredo

pkgname=rnnoise-dl1bz-git
pkgver=_r160.gbd495f7
pkgrel=1
pkgdesc="A noise suppression library based on a recurrent neural network"
arch=($CARCH)
url="https://github.com/dl1bz/${pkgname%-dl1bz-git}"
license=(BSD-3-Clause)
depends=(glibc)
makedepends=(git)
conflicts=(${pkgname%-dl1bz-git})
provides=(${pkgname%-dl1bz-git})
source=("git+$url.git")
makedepends=('wget')
sha256sums=('SKIP')

pkgver() {
  cd ${pkgname%-dl1bz-git}
  _ver="$(git describe | sed 's/^v//;s/-.*//')"
  echo "${_ver}_r$(git rev-list --count HEAD).g$(git rev-parse --short HEAD)"
}

prepare() {
  cd ${pkgname%-dl1bz-git}
  NOCONFIGURE=1 ./autogen.sh
}

build() {
  cd ${pkgname%-dl1bz-git}
  ./configure --prefix=/usr
  make
}

package() {
  cd ${pkgname%-dl1bz-git}
  make DESTDIR="$pkgdir/" install
  install -Dm644 COPYING -t "$pkgdir/usr/share/licenses/$pkgname/"
}
