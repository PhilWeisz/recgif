# Maintainer: Philipp Weiss <philipp.andre.weiss@gmail.com>
pkgname=recgif
pkgver=1.0.1
pkgrel=1
pkgdesc="Simple X11 rectangle GIF screen recorder (drag-select, record, export)"
arch=('any')
url="https://github.com/PhilWeisz/recgif"
license=('MIT')
depends=('python' 'python-gobject' 'gtk3' 'python-cairo' 'ffmpeg' 'slop' 'gifski')
optdepends=('libnotify: desktop notification when a GIF is saved')
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('SKIP')  # replace with `makepkg -g` output once the tag is published

package() {
    cd "$srcdir/$pkgname-$pkgver"
    install -Dm755 recgif "$pkgdir/usr/bin/recgif"
    install -Dm644 recgif.desktop "$pkgdir/usr/share/applications/recgif.desktop"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
