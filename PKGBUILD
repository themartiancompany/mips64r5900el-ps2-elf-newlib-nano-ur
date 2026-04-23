# SPDX-License-Identifier: AGPL-3.0

#    -----------------------------------------------------
#    Copyright © 2023, 2024, 2025, 2026
#                Pellegrino Prevete
#
#    All rights reserved
#    -----------------------------------------------------
#
#    This program is free software: you can redistribute
#    it and/or modify it under the terms of the
#    GNU Affero General Public License as published by
#    the Free Software Foundation, either version 3 of
#    the License, or (at your option) any later version.
#
#    This program is distributed in the hope that it
#    will be useful, but WITHOUT ANY WARRANTY;
#    without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
#    See the GNU Affero General Public License for
#    more details.
#
#    You should have received a copy of the
#    GNU Affero General Public License
#    along with this program.
#    If not, see <https://www.gnu.org/licenses/>.

# Maintainers:
#   Truocolo
#     <truocolo@aol.com>
#     <truocolo@0x6E5163fC4BFc1511Dbe06bB605cc14a3e462332b>
#   Pellegrino Prevete (dvorak)
#     <pellegrinoprevete@gmail.com>
#     <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>

# shellcheck disable=SC2034
_os="$(
  uname \
    -o)"
_evmfs_available="$(
  command \
    -v \
    "evmfs" || \
    true)"
if [[ ! -v "_evmfs" ]]; then
  if [[ "${_evmfs_available}" != "" ]]; then
    _evmfs="true"
  elif [[ "${_evmfs_available}" == "" ]]; then
    _evmfs="false"
  fi
fi
if [[ ! -v "_git" ]]; then
  _git="true"
fi
if [[ ! -v "_git_service" ]]; then
  _git_service="github"
fi
if [[ ! -v "_http" ]]; then
  _http="https://${_git_service}.com"
fi
if [[ ! -v "_ns" ]]; then
  _ns="themartiancompany"
  _ns="ps2dev"
fi
target=mips64r5900el-ps2-elf
_module="ee"
_platform="ps2"
_base="toolchain"
_component=newlib
_variant=nano
_pkg="${_component}-${_variant}"
_repo_name="${_platform}${_base}-${_module}"
pkgbase="${target}-${_pkg}"
pkgname=(
  "${pkgbase}"
)
pkgver="4.1.0"
_pkgver="v${pkgver}"
_commit="6b90d31371ff4e0f41d64d7539038864899a6b40"
pkgrel=1
_pkgdesc=(
  "A C library intended for use"
  "on embedded systems (${target},"
  "nano version)."
)
pkgdesc="${_pkgdesc[*]}"
arch=(
  "aarch64"
  "arm"
  "armv7l"
  "armv8l"
  "i686"
  "mips"
  "pentium4"
  "powerpc"
  'x86_64'
)
license=(
  'BSD'
)
_local="ssh://git@127.0.0.1:/home/git"
url="${_http}/${_ns}/${_repo_name}"
makedepends=(
  "${target}-gcc"
  "make"
)
if [[ "${_git}" == "true" ]]; then
  makedepends+=(
    "git"
  )
fi
optdepends=()
source=()
sha256sums=()
_branch="${_module}-${_pkgver}"
_tag_name="commit"
_url="${_http}/${_ns}/${_component}"
if [[ "${_tag_name}" == "branch" ]]; then
  _tag="${_pkgver}"
elif [[ "${_tag_name}" == "commit" ]]; then
  _tag="${_commit}"
fi
_tarname="${target}-${_component}-${_tag}"
if [[ "${_git}" == "true" ]]; then
  _src="${_tarname}::git+${_url}#${_tag_name}=${_tag}"
  _sum="SKIP"
fi
source+=(
  "${_src}" 
)
# source=(
#   "${target}-newlib::git+${_local}/${_platform}-newlib#commit=${_branch}"
# )
sha256sums+=(
  "${_sum}"
)

_make_opts=()
if [[ "${_os}" == "GNU/Linux" ]]; then
  _n_cpu="$(
    getconf \
      _NPROCESSORS_ONLN)"
  _make_opts+=(
    -j
      "${_n_cpu}"
  )
fi

cflags=(
  -static
  -Wno-implicit-function-declaration
)
ldflags=()
if [[ -v "LDFLAGS" ]]; then
  ldflags+=(
    ${LDFLAGS}
  )
fi
ldflags+=(
  -Bstatic
  -s
)

# shellcheck disable=SC2154
build() {
  local \
    _build_opts=() \
    _configure_opts=() \
    _cflags=() \
    _ldflags=() \
    _target
  CFLAGS=""
  CXXFLAGS=""
  CPPFLAGS=""
  LDFLAGS=""
  export \
    CFLAGS \
    CXXFLAGS \
    CPPFLAGS \
    LDFLAGS
  _cflags+=(
    "${cflags[@]}"
    # -O2
    # -D_FORTIFY_SOURCE=0
  )
  _ldflags+=(
    "${ldflags[@]}"
    # -ldl
  )
  _build_opts+=(
    "${_make_opts[@]}"
    CFLAGS="${_cflags[*]}"
    CPPFLAGS="${_cflags[*]}"
    LDFLAGS="${_ldflags[*]}"
  )
  cd \
    "${srcdir}/${_tarname}"
  for _target in "${target}"; do
    rm \
      -rf \
      "build-${_target}"
    mkdir \
      -p \
      "build-${_target}"
    cd \
      "build-${_target}"
    _configure_opts+=(
      --prefix="/usr"
      --target="${_target}"
      --includedir="/usr/include/${_pkg}"
      --disable-newlib-supplied-syscall
      --enable-newlib-reent-small
      --disable-newlib-fvwrite-in-streamio
      --disable-newlib-fseek-optimization
      --disable-newlib-wide-orient
      --disable-newlib-nano-malloc
      --disable-newlib-unbuf-stream-opt
      --enable-lite-exit
      --enable-newlib-global-atexit
      --enable-newlib-nano-formatted-io
      --disable-nls
    )
    # CFLAGS_FOR_TARGET="-02" \
    CFLAGS_FOR_TARGET="-DPREFER_SIZE_OVER_SPEED=1 -Os" \
    CFLAGS="${_cflags[*]}" \
    "../configure" \
      "${_configure_opts[@]}"
    make \
      "${_build_opts[@]}" \
      all
    cd \
      ".."
  done
}

# shellcheck disable=SC2154
package() {
  local \
    _target \
    _include \
    _lib \
    _oldpwd
  _include="${pkgdir}/usr/${target}/include/${_pkg}"
  _lib="${pkgdir}/usr/${target}/lib/${_pkg}"
  mkdir \
    -p \
    "${pkgdir}/${_component}-include"
  mkdir \
    -p \
    "${pkgdir}/${_component}-lib"
  cd \
    "${srcdir}/${_tarname}"
  for _target in "mips64r5900el-ps2-elf"; do
    cd \
      "build-${_target}"
    _oldpwd="${PWD}"
    make \
      DESTDIR="${pkgdir}" \
      "${_make_opts[@]}" \
      install-strip
    cd \
      "${pkgdir}/usr/${_target}/lib"
    mv \
      "libc.a" \
      "libc_nano.a"
    mv \
      "libg.a" \
      "libg_nano.a"
    mv \
      "libm.a" \
      "libm_nano.a"
    cd \
      "${_oldpwd}"
    mv \
      "${pkgdir}/usr/${target}/include/"* \
      "${pkgdir}/${_component}-include"
    mkdir \
      -p \
      "${_include}"
    mv \
      "${pkgdir}/${_component}-include/"* \
      "${_include}"
    mv \
      "${pkgdir}/usr/${target}/lib/"* \
      "${pkgdir}/${_component}-lib"
    mkdir \
      -p \
      "${_lib}"
    mkdir \
      -p \
      "${pkgdir}/usr/lib/"
    mv \
      "${pkgdir}/newlib-lib/"* \
      "${_lib}"
    cd \
      "${pkgdir}/usr/${_target}/lib"
    ln \
      -s \
      "/usr/${_target}/lib/${_pkg}/libc_nano.a" libc_nano.a
    ln -s "/usr/${_target}/lib/${_pkg}/libg_nano.a" libg_nano.a
    ln -s "/usr/${_target}/lib/${_pkg}/libm_nano.a" libm_nano.a
    cd ..
  done
  rm -rf "${pkgdir}/newlib-include" # "${pkgdir}/newlib-lib"
}
