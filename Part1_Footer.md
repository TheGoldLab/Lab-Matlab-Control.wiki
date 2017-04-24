function demoDrawableText(delay)

if nargin < 1

delay = 2;

end

tx = dotsDrawableText();

tx2 = dotsDrawableText();

tx.string = 'Juniper juice';

tx2.string = 'hello';

tx.color = [0 128 64];

tx2.color = [250 25 250];

dotsTheScreen.openWindow();

dotsDrawable.drawFrame({tx});

pause(delay)

dotsDrawable.drawFrame({tx2});

pause(delay)

tx.isVisible = false;

dotsDrawable.drawFrame({tx});

pause(delay)

tx.isVisible = true;

tx.y = 4;

dotsDrawable.drawFrame({tx tx2});

pause(delay);

dotsTheScreen.closeWindow();