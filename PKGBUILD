# shellcheck disable=all

# Maintainer: BanHammer  <no@e.mail>

pkgname="myxterm-appimage"
pkgver=0.1.3
pkgrel=1
pkgdesc="Free, open-source SSH client and connection manager for macOS, Windows and Linux: tabbed SSH, Telnet and serial, SFTP panel and commander, tunnels, X11, built-in RDP tab, VNC via your viewer. Rust + GPUI."
arch=('x86_64')
url="https://github.com/adramelech/MyXterm"
license=('Apache-2.0')
depends=('zlib' 'hicolor-icon-theme' 'fuse2')
options=(!strip !debug)
_appimage="${pkgname}-${pkgver}.AppImage"
source_x86_64=("${_appimage}::https://github.com/adramelech/MyXterm/releases/download/v${pkgver}/MyXterm-${pkgver}-x86_64.AppImage")
noextract=("${_appimage}")
sha256sums_x86_64=('SKIP')
appname="myxterm"

prepare() {
    chmod +x "${_appimage}"
    ./"${_appimage}" --appimage-extract
}

build() {
    # Adjust .desktop so it will work outside of AppImage container
    sed -i -E "s|Exec=${appname}|Exec=env DESKTOPINTEGRATION=false /usr/bin/${appname}|"\
        "squashfs-root/org.myxterm.MyXterm.desktop"

    # Fix permissions; .AppImage permissions are 700 for all directories
    chmod -R a-x+rX squashfs-root/usr
}

package() {
    # AppImage
    install -Dm755 "${srcdir}/${_appimage}" "${pkgdir}/opt/${pkgname}/${pkgname}.AppImage"

    # Desktop file
    install -Dm644 "${srcdir}/squashfs-root/org.myxterm.MyXterm.desktop"\
            "${pkgdir}/usr/share/applications/${appname}.desktop"

    # Icon images
    install -dm755 "${pkgdir}/usr/share/"
    cp -a "${srcdir}/squashfs-root/usr/share/icons" "${pkgdir}/usr/share/"

    # Symlink executable
    install -dm755 "${pkgdir}/usr/bin"
    ln -s "/opt/${pkgname}/${pkgname}.AppImage" "${pkgdir}/usr/bin/${appname}"
}
