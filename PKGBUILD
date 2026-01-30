# Maintainer: CachyOS Team

pkgname=cachyos-server-settings
pkgver=1.0.0
pkgrel=1
pkgdesc="CachyOS Server Edition settings - sysctl tuning, SSH hardening, systemd optimization, and firewall templates"
arch=('any')
url="https://github.com/CachyOS/cachyos-server-settings"
license=('GPL-3.0-or-later')
depends=(
    'openssh'
    'nftables'
)
optdepends=(
    'fail2ban: additional brute-force protection for SSH'
    'chrony: NTP time synchronization'
    'ufw: simplified firewall management'
)
provides=('cachyos-server-settings')
conflicts=('cachyos-settings')
groups=('cachyos-server')
source=()
sha256sums=()

package() {
    install -d "$pkgdir/usr"
    cp -rf "$startdir/usr" "$pkgdir/"

    # Set proper permissions
    find "$pkgdir/usr" -type d -exec chmod 755 {} \;
    find "$pkgdir/usr" -type f -exec chmod 644 {} \;

    # Make nftables file executable for direct execution
    chmod 755 "$pkgdir/usr/lib/nftables/cachyos-server-firewall.nft"
}
