FROM debian:buster
MAINTAINER Daniel Sobe <hardcoredaniel@seznam.cz>

RUN apt update

RUN apt install -y gcc g++ make cmake 
RUN apt install -y mingw-w64
RUN apt install -y wine

RUN apt-get clean

ADD debian10/toolchain-mingw64.cmake .

