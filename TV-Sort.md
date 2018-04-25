`
// ==UserScript==
// @name         Full Length Alert signal box & alphabetic alert ordering
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Increases the alert signal box to 100% row length.
// @author       sokol815 LTC: LNpicahdGTFpuXNEhTVoUErPb6EEjBdmwg
// @match        https://www.tradingview.com/*
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    var css = `
.tv-alert-dialog__group-item--left, .tv-alert-dialog__group-item--right {
    width: 100% !important;
}
`;

    var head = document.head || document.getElementsByTagName('head')[0], style = document.createElement('style');

    style.type = 'text/css';
    if(style.styleSheet){
        style.styleSheet.cssText = css;
    } else {
        style.appendChild(document.createTextNode(css));
    }
    head.appendChild(style);
})();

window.ignoreRepaint = false;
window.orderDebounce = null;

function debounceOrdering(){
    if( window.ignoreRepaint ) {
        return;
    }
    clearTimeout( window.orderDebounce );

    window.orderDebounce = setTimeout(function(){
        orderAlerts();
    }, 1000 );
}

function orderAlerts(){
    if( window.ignoreRepaint ) {
        return;
    }
    var start = Date.now();
    window.ignoreRepaint = true;
    var items = [];

    var table = $('.alerts-manage-widget table');

    var rows = $('.alerts-manage-widget .alert-list tbody tr');
    console.log('had ' + rows.length + ' rows.');
    for( var i = 0; i < rows.length; i++ ) {
        var cur = $(rows[i]).find('div .apply-common-tooltip:first').text().split(',')[0];
        items.push({
            key: cur,
            val: $(rows[i])
        });
    }

    items.sort(function(a,b){
        if( a.key < b.key ) { return -1; }
        if( a.key > b.key ) { return 1; }
        return 0;
    });

    for( var i = 0; i < items.length; i++ ) {
        table.children('tbody').append(items[i].val);
    }
    var end = Date.now() - start;

    console.log( 'ordered alerts in ' + end + ' ms.' );
    window.ignoreRepaint = false;
}

(function(ns, fetch){
    if(typeof fetch !== 'function') return;

  ns.fetch = function() {
    var interested = false;
    if( arguments && arguments[0].indexOf('alerts') > -1 && arguments[1] && arguments[1]['body'] ) {
        var b = JSON.parse(arguments[1]['body']);
        if( b.m == "list_alerts" && b.p && b.p.limit == 30 ) {
            interested = true;
        }
    }
    var out = fetch.apply(this, arguments);
    out.then(function(response) {
        if( interested && response.ok && response.url.indexOf('alerts') > -1 ) {
            console.warn('new Alerts received, do another round.');
            setTimeout(function(){
                window.continueFetching(-1000);
            },500);
            setTimeout(function(){
                window.continueFetching(-10000);
            },1000);
        }
    });

    return out;
  };

}(window, window.fetch));


window.isFetching = false;

window.continueFetching = function(top) {
    if( window.isFetching) {
        return;
    }
    window.isFetching = true;
    var rows = $('.alerts-manage-widget .alert-list tbody tr');
    console.log('had ' + rows.length + ' rows.');
    var event = jQuery.Event( "mousewheel" );
    event.deltaY = -1;
    event.originalEvent = { type: 2 };
    $('.widgetbar-widgetbody.alerts-widget.alerts-manage-widget div.widget-inner')[0].style.top = top+'px';
    $('.widgetbar-widgetbody.alerts-widget.alerts-manage-widget').trigger( event );
    setTimeout(function(){
        $('.widgetbar-widgetbody.alerts-widget.alerts-manage-widget div.widget-inner')[0].style.top = '0px';
    },250);
    window.isFetching = false;
};




setTimeout(function(){
    var stepWaitTime = 2000;
    $(document).ready(function(){
        console.log('continuing setup...');
        $('.alerts-manage-widget').on('DOMSubtreeModified', function(e){
            debounceOrdering();
        });
        debounceOrdering();
        window.continueFetching(-10000);
    });

}, 3000);

`