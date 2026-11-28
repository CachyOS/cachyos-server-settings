# Maintainer: CachyOS Team

pkgname=cachyos-server-settings
pkgver=1.1.0
pkgrel=1
pkgdesc="CachyOS Server Edition settings - sysctl, I/O, THP, systemd defaults, and opt-in SSH/firewall templates"
arch=('any')
url="https://github.com/CachyOS/cachyos-server-settings"
license=('GPL-3.0-or-later')
depends=(
    'systemd>=256'
)
optdepends=(
    'openssh: SSH hardening template in /usr/share/cachyos-server-settings'
    'nftables: base firewall template in /usr/share/cachyos-server-settings'
    'ufw: simplified firewall management'
    'fail2ban: additional brute-force protection for SSH'
    'chrony: alternative NTP time synchronization'
)
conflicts=('cachyos-settings')
groups=('cachyos-server')
backup=('etc/debuginfod/cachyos.urls')
source=()
sha256sums=()

package() {
    install -d "$pkgdir/etc" "$pkgdir/usr"
    cp -rf "$startdir/etc" "$pkgdir/"
    cp -rf "$startdir/usr" "$pkgdir/"

    # Set proper permissions
    find "$pkgdir/etc" "$pkgdir/usr" -type d -exec chmod 755 {} \;
    find "$pkgdir/etc" "$pkgdir/usr" -type f -exec chmod 644 {} \;
}
