pkgname=python-sphinxcontrib-apidoc
pkgver=0.6.0
pkgrel=1
pkgdesc="A Sphinx extension for running 'sphinx-apidoc' on each build"
arch=('x86_64')
url="https://github.com/sphinx-contrib/apidoc"
license=('BSD-2-Clause')
depends=(
    'python'
    'python-sphinx'
    'python-pbr'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/sphinx-contrib/apidoc/archive/${pkgver}/apidoc-${pkgver}.tar.gz)
sha256sums=(aa62e4c8c762b28029860f52e6cca1280b52f8c6d7647a758a9bef43c71f050d)

build() {
    cd apidoc-${pkgver}

    export PBR_VERSION=${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd apidoc-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
