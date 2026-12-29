CXX=i686-w64-mingw32-g++

SOURCE=tetris.cpp

LIBS= \
	-L./../WinBGIm/src \
	-lbgi \
	-lcomdlg32 \
	-lgdi32 \
	-lole32 \
	-loleaut32 \
	-luuid \
	-lwinmm \
	-lm \

INCLUDE=-I./../WinBGIm/include

OUTPUT=tetris.exe

CPPFLAGS=-static-libgcc -static-libstdc++

all:
	$(MAKE) --directory=../WinBGIm/src
	$(CXX) -o $(OUTPUT) $(CPPFLAGS) $(SOURCE) $(LIBS) $(INCLUDE)

clean:
	$(MAKE) --directory=../WinBGIm/src clean
	rm -rf $(OUTPUT)
